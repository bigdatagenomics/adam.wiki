Conventions for genomic coordinates are a often-debated topic in some areas of bioinformatics.  There are (essentially) three design axes for a simple 1-D coordinate system: 

1. 'space' vs 'residue' coordinates: Is it the bases themselves that are numbered? Or the 'spaces' between the bases that are numbered?
2. 0- vs. 1-based numbering schemes: do you start counting at 0 or 1? 
3. closed- vs. half-open ranges: essentially, when we give a range of "10 to 20", are we talking about 10 bases or 11? 

As it turns out, the "closed vs. half-open ranges" question doesn't make much sense in the context of space coordinates -- so in the end, we have three design decisions and _7_ possible design options for a genomic coordinate system.  Needless to say, every single one of these options has been chosen by _some_ bioinformatics platform, tool, or file-format released in the wild today.

Here in ADAM, we have (somewhat arbitrarily) chosen the following genomic coordinate conventions: 

1. residue coordinates: we number the residues themselves, not the spaces between them.
2. 0-based counting: we start at 0.
3. half-open ranges: "[0, 10]" indicates a region which is 10 bases long.

