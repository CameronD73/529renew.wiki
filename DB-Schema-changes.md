# current schema

There are two main tables: the tester ID and the segment pairs.

The crucial key lies in the tester UID (unique identification code) that 23 and me uses to reference each person (actually DNA test).
This is a 64-bit unsigned integer represented in URLs as 16 hex digits, which raises the following issues...
* integers in sqlite3 are [always signed](https://sqlite.org/datatype3.html).
* integers in the javascript Number [do not exist](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/Math) - There is now [the BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) as an arbitrarily large integer but using it would not solve all the issues.
* simple operations using large integers with be converted into js double precision floating point, which is not an exact representation of the original number. Thus entering the number into the sqlite tables will rarely return the correct tester UID and near enough is not good enough.
* attempting to use bigint values is cumbersome (and unnecessary)
* the code relies on the pair of UIDs in the segment table being in order - higher value first.  This seems to be purely for lookup efficiency, as the actual values appear to be arbitrary.  Mixing signed and unsigned integers will probably be ok in this exact context, but is looking for trouble.
* the consequence of this numerical mess is that the original coder chose to split the ID into two 32-bit numbers. Hence _id_1_ and _id_2_ are the high and low order parts of the UID.

## tester ID
``` SQL 

CREATE TABLE IF NOT EXISTS "idalias" (
	"id_1"	INTEGER NOT NULL,
	"id_2"	INTEGER NOT NULL,
	"name"	TEXT NOT NULL,
	"date"	TEXT NOT NULL,
	"company_id"	INTEGER NOT NULL
);
CREATE INDEX IF NOT EXISTS "idalias_ids" ON "idalias" (
	"id_1",
	"id_2"
);
CREATE UNIQUE INDEX IF NOT EXISTS "idalias_ids_names" ON "idalias" (
	"id_1",
	"id_2",
	"name",
	"company_id"
);
```
## segment pair
``` SQL 
CREATE TABLE IF NOT EXISTS "ibdsegs" (
	"id1_1"	INTEGER NOT NULL,
	"id1_2"	INTEGER NOT NULL,
	"id2_1"	INTEGER NOT NULL,
	"id2_2"	INTEGER NOT NULL,
	"chromosome"	INTEGER NOT NULL,
	"start"	INTEGER NOT NULL,
	"end"	INTEGER NOT NULL,
	"centimorgans"	REAL NOT NULL,
	"snps"	INTEGER NOT NULL,
	"phase1"	INTEGER,
	"relationship1"	TEXT,
	"phase2"	INTEGER,
	"relationship2"	TEXT,
	"date"	TEXT NOT NULL,
	"comment"	TEXT,
	"build"	INTEGER NOT NULL DEFAULT 36
);


CREATE INDEX IF NOT EXISTS "ibdsegs_id1" ON "ibdsegs" (
	"id1_1",
	"id1_2"
);
CREATE INDEX IF NOT EXISTS "ibdsegs_id2" ON "ibdsegs" (
	"id2_1",
	"id2_2"
);
CREATE INDEX IF NOT EXISTS "ibdsegs_ids" ON "ibdsegs" (
	"id1_1",
	"id1_2",
	"id2_1",
	"id2_2"
);
CREATE INDEX IF NOT EXISTS "ibssegs_chromosomes" ON "ibdsegs" (
	"chromosome"
);
CREATE INDEX IF NOT EXISTS "ibssegs_chromosomes_id1" ON "ibdsegs" (
	"id1_1",
	"id1_2",
	"chromosome"
);
CREATE INDEX IF NOT EXISTS "ibssegs_chromosomes_id2" ON "ibdsegs" (
	"id2_1",
	"id2_2",
	"chromosome"
);
CREATE UNIQUE INDEX IF NOT EXISTS "ibssegs_ids_chromosomes_segs" ON "ibdsegs" (
	"id1_1",
	"id1_2",
	"id2_1",
	"id2_2",
	"chromosome",
	"start",
	"end",
	"build"
);
```

# proposed new schema 
We should take this opportunity to modify the database where improvements can be made and reduncancies removed.
## Issues
* Code could be much simplified if the UID is stored simply as a text string and a separate primary key created for the idalias table (aliased to ROWID).  This can then be used as the single integer key for each tester 1 and 2 in the segment table.
* is `company_id` any use?
* `build` number - build 37 has been the only one used for a long time - we leave in the field in case they ever decide to update to the last decade's standard reference genome, but I would propose removing any build-36 support and not reimporting those segments.
### Phase, Relationship and Comments (Ancestors)
* I don't clearly understand how `phase` and `relationship` fields are intended to be used in the segment table.  They are entered manually into the boxes when displayMode is set to _Edit phasing and Ancestors_. However, they really only make sense when this DB applies to only a single DNA tester. Consider - I manage two profiles: mine and my mother's. A person who matches my mother's paternal side will be phased *M* for me but *P* for my mother's kit. To do this unambiguously would probably need a separate table in the database.
* `phase` is available in some cases from 23 and me (when either parent has tested). 529 code does not collect this data, even though it is available on the original page.  (However I don't know how to access it).
* `Notes` that you may have attached to matches are available and could be saved to comments but are not.
* both `phase` and `notes` are available in the csv download from 23 and me, so there is less need for 529 to collect them as well. `relationship`s (as well as `phase` and `notes` are much better handled in GDAT, so if that is the only purpose for these fields then it is much better to ignore them. Or even remove them.