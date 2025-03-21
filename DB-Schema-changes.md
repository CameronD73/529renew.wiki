# Schema for Sqlite-WASM
The change imposed by the demise of WebSQL requires substantial code change, so I might as well remove a few kludges and perhaps prepare for a few improvements.

Whether the added complexity makes up for the more efficient storage remains to be seen.  In particular, the "chromosome 100 and 200" special entries have been shifted to the DNAmatches table.

A _Profile person_ refers to a DNA test kit that is managed under this account.
The _DNArelative_ table contains data relating to a match between a profile person and one other.
The _DNAmatch_ table contains match data between any two testers of interest, which may or may not include a profile person.
## tables as at DB structure V5 (Mar 2025)
### profiles
``` SQL
    IDprofile   TEXT (P.K.)
    pname       TEXT UNIQUE not NULL
```
Simply the UIDs of each kit managed under this account, along with a short name the user can use to identify the kit (does not have to match the name in the idalias table)
### idalias
Unique data for a single person who has done a DNA test with 23 and Me.
``` SQL
    IDText   TEXT primary key,          -- the tester's unique ID
    name     TEXT,          -- the tester's name
    "date"   TEXT,          -- the date they were added to the DB
    hapMat   TEXT,          -- maternal haplogroup
    hapPat   TEXT,          -- maternal haplogroup
    bYear    INTEGER        -- a birth year, if they have shared it.
    sex      TEXT
    familySurnames   TEXT   -- null if no values are given, otherwise json-encoded array of names
    familyLocations  TEXT   -- null if no values are given, otherwise json-encoded array of places
    familyTreeURL    TEXT   -- null if no values are given, the url listed for a person's external tree
    lastUpdated      TEXT   -- value auto-updated by trigger when any part of record is updated - used to decide on saving
```

### DNArelatives
Information about relationship between a profile person and another tester (everybody who has a line on 23andMe's "DNA Relatives" page. There is exactly one record for each such pair of people.
Comments entered on 23 and Me are specific to a relative _in relation to a profile_, so cannot be in idalias table because that table only has one record per tester.
``` SQL
    IDprofile    TEXT PK,       -- the ID of the profile person
    IDrelative   TEXT  PK,      -- the unique ID of the tester who shares DNA with the profile
    ICWScanned   INTEGER        -- null if unscanned; bit-mapped value:
                                    -- 1 if ICWs between this relative and profile have been scanned
                                    -- 2 if we have done a "triangulation" run of ICWs for this profile/relative pair. (not yet implemented)
                                    -- 8 if user requested a forced rescan
    datescanned  TEXT,          -- the date this pair's  relatives in common were last checked for triangulations.
    side         TEXT,          -- if maternal/paternal has been indicated.
    comment      TEXT,          -- the comment field from the import
    knownRel     TEXT           -- if tester has assigned a known family relationship between profile and tester - else emepty string
    lastUpdated  TEXT           -- value auto-updated by trigger when any part of record is updated - used to decide on saving
```
### DNAmatches
data for any two people who share DNA.
There is usually  one record for each pair of people, but can be two if they switch between hiding and revealing their segments.
``` SQL
    ID1     TEXT  PK,       -- the unique ID of tester 1
    ID2     TEXT  PK,       -- the unique ID of tester 2
    ishidden  INTEGER PK,      -- 0 if segments are available, 1 if segment details are hidden
    pctshared  REAL,        -- the percent shared dna
    cMtotal    REAL         -- the calculated or supplied centiMorgan value
    nsegs      INTEGER      -- the number of shared segments
    hasSegs    INTEGER      -- boolean: 1 if we have stored matching segment data; 0 otherwise
    lastUpdated  TEXT       -- value auto-updated by trigger when any part of record is updated - used to decide on saving
    largestSeg   REAL       -- the size in cM of the largest shared segment between these two testers.
    predictedRelOld  TEXT   -- the original "predicted relationship" 23 and me suggests between these two
    predictedRel  TEXT      -- the "predicted relationship" 23 and me suggests (algorithm updated early 2025 and slowly rolled out).
```

### ibdsegs, ibdsegsFull
Data for one shared segment of DNA between two testers.
There is one record for each segment reported by 23andMe .
23andMe reports "any" and "full-match" segments separately where I use "any" to mean at least half-IBD match.
Where a particular segment is reported as a "full-IBD" match, such as between siblings,
there will also be a separate entry in the "any" category that covers the same range as the full segment (and is often larger).
There is no plan to use the full-ibd information,
but at least keeping track of them separately can avoid conflicts in primary keys and will reduce redundant information in GDAT.

ID1 and ID2 are always saved in alphabetical order to make later search easier.

``` SQL
    ID1     TEXT  PK,       -- the unique ID of tester 1
    ID2     TEXT  PK,       -- the unique ID of tester 2
    chromosome INTEGER,     -- chromosome number, or 23 for X
    start      INTEGER,     -- the MBase address of the start of the shared segment region
    end        INTEGER,     -- the MBase address of the end of the shared segment region
    cM         REAL         -- the calculated or supplied centiMorgan value
    snps       INTEGER      -- the number of SNPs in this shared segment
```


### ICWsets
A set of 3-way in-common matches. 
There is no real distinction between id2 and id3, so they are inserted in alphabetical order to make later search easier (sometimes).

_**to be decided**_: how to handle if more than one is a profile person? at the moment two separate entries should exist for p1-p2-rel and p2-p1-rel
``` SQL
    IDprofile   TEXT,          -- the ID of the profile person
    ID2         TEXT,          -- the ID of the first relative 
    ID3         TEXT,          -- the ID of the 3rd tester
    chromosome  INTEGER        -- one of the following: a chromosome on which the 3-way overlap (quasi-triangulation) occurs
                               --                       0 - there is known to be no overlap
                               --                       -1 - we don't know (from the days we could see DNA segs),
                               --                       -2 - at least one tester has hidden dna
    start       INTEGER,       -- the MBase address of the start of the mutual overlap region (or zero)
    end         INTEGER        -- the MBase address of the end of the mutual overlap region (or zero)
```
This table records all the 3-way ICW values reported by 23 and Me, and whether there is actually any overlapping match for all 3 testers.
We have to allow for the possibility of multiple records for one set of 3 people, especially when two may be closely related.
Consequently, we leave ROWID as the primary key and impose no uniqueness constraints (otherwise it would have to be p1, id2, id3, chromosome, start)

Now that all DNA is hidden, I don't think the distinction between chromosome -2 and -1 is clear-cut.

### ICWSegXref
``` SQL
    ICWset_row    INTEGER      -- a ROWID value in the ICWsets table
    segment_row   INTEGER      -- a ROWID value in the ibdsegs table
```
This is a cross-reference table identifying all matching segment pairs in a 3-way ICW



### settings
A copy of the settings normally kept in local storage.

### DBversion
just a version number in case we ever need to modify the schema.

# schema for 529 and You

There are two main tables: the tester ID and the segment pairs.

The crucial key lies in the tester UID (unique identification code) that 23 and me uses to reference each person (actually DNA test).
This is a 64-bit unsigned integer represented in URLs as 16 hex digits, which raises the following issues...
* integers in sqlite3 are [always signed](https://sqlite.org/datatype3.html).
* integers in the javascript Number [do not exist](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Math) - There is now [the BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) as an arbitrarily large integer but using it would not solve all the issues.
* simple operations using large integers with be converted into js double precision floating point, which is not an exact representation of the original number. Thus entering the number into the sqlite tables will rarely return the correct tester UID and near enough is not good enough.
* attempting to use bigint values is cumbersome (and unnecessary)
* the code relies on the pair of UIDs in the segment table being in order - higher value first.  This seems to be purely for lookup efficiency, as the actual values appear to be arbitrary.  Mixing signed and unsigned integers will probably be ok in this exact context, but is looking for trouble.
* the consequence of this numerical mess is that the original coder chose to split the ID into two 32-bit numbers. Hence _id_1_ and _id_2_ are the high and low order parts of the UID.

Table schema are described on [a separate page](https://github.com/CameronD73/529renew/wiki/Manifest-V2-Schema)

# proposed schema - manifest V3, WebSQL
We should take this opportunity to modify the database where improvements can be made and reduncancies removed.
## Main Keys
* Code could be much simplified if the UID is stored simply as a text string and a separate primary key created for the idalias table (aliased to ROWID).  This can then be used as the single integer key for each tester 1 and 2 in the segment table.
* Alternatively, the UID text string itself could be used as the ID. This consumes a bit more than double the space of 64-bit integers in each row, and also seems to increase index size.

After looking at how this would be coded, it looks like using the first option will
1. make the DB more fragile (e.g. any _replace_ operation assigns a new ID if it is autoincrement - it would require some fancy foreign key constraint triggers to make safer)
1. makes the coding more complex, either within the JS code or in the queries. I think any disadvantages in the lookup speed or db size are outweighed by the simpler code in the string options. This is [evaluated on the timing wiki page](DB-Operation-Timing#index-selection)

## Other Issues
* is `company_id` any use?
* `build` number - build 37 has been the only one used for a long time - we leave in the field in case they ever decide to update to the last decade's standard reference genome, but I would propose removing any build-36 support and not reimporting those segments.
### Phase, Relationship and Comments (Ancestors)
These values do not really belong in this table due to their ambiguity, they could be
* retained and ignored,
* deleted, or
* a new table would be needed to actually store these values unambiguously, and would use less space in the db.

## convert old format
This should only be needed for testing. Import should be via the csv file.
Add to the `idalias` table:
``` SQL
	"ID"	INTEGER UNIQUE,
	"IDtext"	TEXT UNIQUE,
	PRIMARY KEY("ID")
```
and add to the ibdsegs table:
``` SQL
	"ID1"	INTEGER,
	"ID2"	INTEGER
```
To populate the alias table
``` SQL
update idalias set ID = _rowid_;
update idalias set IDtext = printf("%08.8x%08.8x", id_1, id_2);
```
And the segment table is a bit trickier,  as an update cannot be done on a join...
``` SQL
update ibdsegs set ID1 =( select  ID from   idalias where ibdsegs.id1_1 = idalias.id_1 and ibdsegs.id1_2 = idalias.id_2 );  
update ibdsegs set ID2 =( select  ID from   idalias where ibdsegs.id2_1 = idalias.id_1 and ibdsegs.id2_2 = idalias.id_2 );  
```
and the next gotcha is that, for efficiency of code, the IDs are always stored highest value first.
The process of assigning a separate ID breaks this, so we need to swap...

```SQL
update ibdsegs set (ID1, ID2) = (ID2, ID1) where ID1 < ID2;
```

Use the following join to check the results...
``` SQL
select ID1, a.name, ID2, b.name, *
	from ibdsegs as s
		join idalias as a on s.id1_1 = a.id_1 and s.id1_2 = a.id_2
		join idalias as b on s.id2_1 = b.id_1 and s.id2_2 = b.id_2 ;
```

After replacing the split integers with separate index as described here, the DB size for my small sample dropped from 2.4MB to 1.5MB.
Then removing all the mainly unused columns (company, phase[12], relationship[12] and comment) made almost no difference (~50kB)