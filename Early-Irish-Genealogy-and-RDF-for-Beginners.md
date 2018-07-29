# Early Irish Genealogy and RDF for Beginners

This guide will take you step by step through how to take an early
Irish Geneaolgy that you will find in most collections then turn it
into a computer, and hopefully human, readable TRiG file.

## Prerequisite Reading

Before you start creating a computer readable version of an early
Irish genealogy, it will be very useful for you to have read the [RDF
1.1 Primer](https://www.w3.org/TR/rdf11-primer/) by the
[W3C](https://www.w3.org) which will orient you in the actions that
you will take within this guide.  It is _highly_ recommended that you
take the time to read the primer before you start.

## Files

[TRiG](https://www.w3.org/TR/trig/) is a plain text file format for
RDF Datasets.  Plain text files are files which have no formatting
attached to them.  There are no fonts, no italics, no bolds, nothing
that you would generally associate with a text file.  **A Microsoft
Word document is not a plain text file** as it contains formatting
codes in a specal format (.doc) within it and is only viewable by a
program which understands those including Word itself and other
programs like [LibreOffice](https://www.libreoffice.org/).

Plain text files can be created on Windows using the Notepad program
which is installed by default.  We will write this tutorial as if you
are using Notepad to create the TRiG files.  There are other ways of
proceeding and there are plenty of software tools avaliable, which
will be covered later, but, for the absolute beginner, Notepad works
well enough.

## Why Plain Text?

Text file formats are preferred through out the software engineering
discipline.  The reasons are two fold. First, they are human
readable. You can open a file or open a recorded session without
special software to interpret the information.  That does not mean
that the information contained is not complex but it does mean that
someone attempting to debug a problem does not need extra tools to
attempt to do so.  Second, parsers can be written (almost all computer
programming languages are, in fact, written in plain text files) so
that a computer program can load the information into whatever binary
store the program chooses.  In terms of databases, this makes
transfering data between two databases a fairly straight forward
process.  This also means that if a user wants to load a file into a
specalist type of database they can as long as the database can read
the plain text files.

In fact large amounts of the internet runs on plain text protocols.
Hypertext Transfer Protocol (HTTP, check your browser address bar and
you will see it right there) being the most famous and most
ubiquitous.

## Creating Your First TRiG File

The first thing you need to do is open Notepad.  This will open a
blank window with a cursor in it.

The second thing you need to do is create your _preamble_ which
contains shortcuts that you can use in the rest of the file while you
are creating the geneaologies.  Copy and past the below into your
Notepad window:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
```

The third thing you need to do is to create your _base url_.  The
early Irish geneaologies are generally broken up into _items_ which
are usually a header written by a scribe to distinguish a line of
decent.  For the purposes of this tutorial, we will be working with
the a fragment of a geneaology from _Laud Misc 610_ and the item will
be "Do genelach Fernmaigi".

To create your base url, you take the URL fragment
`http://example.com` then attach the manuscript abbreviation.  The
manuscript abbreviation for Laud Miscellaneous 610 is Laud Misc 610 by
scholarly convention.  If you are in doubt as to what the abbreviation
should be, look in a recent scholarly book in Celtic Studies at the
abbreviations page in the front and see what they use.  If you are
adding something to a manuscript, you can check the [Github front
page](https://github.com/cyocum/irish-gen) for the project and you can
see the directory names are named after the manuscript.  Use that
directory name.  In this instance, Laud Misc 610 would be
`Laud_Misc_610`. At this point we have a URL of
`http://example.com/Laud_Misc_610`.  You should note that `_` replaces
the space in the name.  Now, you do the same for the last part of the
base url with the item name.  In this case, you have `Do genelach
Fernmaigi`.  To add this to the base url, you do similar to the
manuscript name by replacing the spaces with underscores and any upper
case characters with their lower case equivalents.  Now, the url is
`http://example.com/Laud_Misc_610/do_genelach_fernmaigi`.  The last
thing you need to do is to add the suffix `.trig` to the end of the
url.  So, the full base url for this file is
`http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig`.  We can
now add the base url to the preamble we had above so that it looks
like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
```

Now that we have our preamble we are ready to save our file.  So, go
to File -> Save As then put in `do_genelach_fernmaigi.trig` and click
save.  As you can see, the file name for this item is the same as the
last part of the base url.  In the GitHub site, you will notice that
the directory structure follows the same conventions as building the
base url.  This keeps things organized and tidy.

One thing that you should notice is that all URLs in the file are
surrounded by `<>`.

Now that we have the preamble, it is time to identify the manuscript
for this file to the computer.  This is done by a _named graph_.  In
this case, you wrap all the other information to identify to
the computer which manuscript this genealogy comes from.  Your file
should now look like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {

}
```

After the named graph, it is time to add some metadata to the file.
This metadata is to help identify where the information came from for
anyone who might be interested to go looking.  This also makes the
metadata computer readable and it is usually the first bit RDF you
will encounter in an IrishGen file.  The metadata follows two
different standards.  The first is the [Dublin Core Metadata
Initiative](http://dublincore.org/documents/dces/).  The second is
[Prov](https://www.w3.org/TR/prov-o/) .  You do not need to know much
about these only that you need to provide enough information for
someone reading the file (human or computer) to track down where the
information came from.  This is important for scholarly purposes and
provenance tracking.

To add the metadata, the file should now look like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

}
```

You will notice several things here.  First, the prefixes you put in
the file in the preabmle are now used in the file.  The prefixes are
shortcuts for the full urls which are declared next to them.  Thus,
the `dcterms` and `dctype` are actually the URLs as you declared them
in the preamble but they are more readable in this form.  The parts
after the `:` are not arbitrary but you can ignore them for the
purposes of this guide.  You just need to fill in the the last part of
the triple with the information needed.  The `dcterms:title` triple is
the name of the item that you are encoding The `@sga` is the language
tag for Old Irish and identifies the language of the title.  The
`dcterms:isFormatOf` triple and the `prov:asDerivedFrom` is the URL
from where you obtained the information.

Now that we have the provenance information, we can actually get to
the meat of the genealogy.

## Genealogy

For this example, we are using the geneological item "Do genelach
Fernmaigi" from Laud Misc 610 which looks like this:

```
Lethlobor m. Fhogartaig m. Muiredaig m. Laidgnén m. Fogartaig m. Donnacáin m. Fogartaig
m. Rúadrach m. Máilfothardaig m. Arthraich Artrach m. Aithechda m. Máilduib m.
Máilfothardaig m. Cronáin m. Fergusa m. Nadslúaig m. Daim argait m. Echach m.
Cremthaind Léith m. Féicc m. Dega Duirn m. Rochatha m. Colla Fochrích m. Echdach
Doimlén.
```

You will notice that each person is seperated by an `m.` which stands
for `mac` and denotes each generation.  This is called a "string
genealogy" and you will encounter many of these in the manuscripts.

Each person in the genealogy above will be given a place in the file.
We will begin with Lethlober.  To add Lethlobor to the database, you
need to "mint" a URL for him.  This is the base URL from above plus
`#` then his name as it appears in the genealogy.  It should look like
this:

```
http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig#Lethlober
```

However, because we created and declared a base url above, we can
leave out the base url altogether and just have:

```
#Lethlober
```

Now, we need to take Lethlobor's URL and add it to a triple.  In this
case, we will add the part `a foaf:Person`.  This declares that
Lethlober is a Person and not some other kind of thing in the
database.  So, if we were to then add this to our file, it should look
like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

  <#Lethlober> a foaf:Person.
}
```

This is useful.  We want to know that Lethlober is in the "Do genelach
Fernmaigi" genealogical item in the manuscript Laud Misc 610 which is
what this does.  A computer can store this information and search for
it later.  However, we would like to add a few more bits of
information to this to make it even more useful.  Let us add the fact
that Lethlober's name is in the nominative.  This can be useful if we
are searching for particular names in the database and in particular
nominal cases.

IrishGen has a predicate for that `irishRel:nomName` which states what
Lethlober's nominative name is to the computer.  This looks like:

```turtle
<#Lethlober> irishRel:nomName "Lethlober".
```

So adding that to our file:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

  <#Lethlober> a foaf:Person.
  <#Lethlober> irishRel:nomName "Lethlober".
}
```

Now it is time to link Lethlober to his father Fhogartaig.  This is
done by using the `rel:childOf` predicate.  Remember, you can mint
URLs at any time as long as you follow the convention set above.  So,
to link Lethlober to Fhogartaig, our file would look like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

  <#Lethlober> a foaf:Person.
  <#Lethlober> irishRel:nomName "Lethlober".
  <#Lethlober> rel:childOf <#Fhogartaig>.
}
```

This is valid and it is fine but it is a bit verbose.  We need to
state `<#Lethlober>` over and over again to add more information to
his URL.  TRiG has a shortcut for this by using the
[predicateObjectList](https://www.w3.org/TR/turtle/#predicate-lists)
`;`.  So we can change the file to:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

  <#Lethlober> a foaf:Person;
               irishRel:nomName "Lethlober";
			   rel:childOf <#Fhogartaig>.
}
```

Now if we have added a link to `<#Fhogartaig>` we should create the
rest of the information for him.  If this were the end of the
genealogical string, the file would look like this:

```turtle
@base <http://example.com/Laud_Misc_610/do_genelach_fernmaigi.trig>.
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix foaf:  <http://xmlns.com/foaf/0.1/> .
@prefix rel: <http://purl.org/vocab/relationship/>.
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix dctype: <http://purl.org/dc/dcmitype/> .
@prefix irishRel: <http://example.com/earlyIrishRelationship.ttl#> .
@prefix prov: <http://www.w3.org/ns/prov#> .

<http://example.com/Laud_Misc_610> {
  <>
    a dctype:Dataset;
    dcterms:title "Do genelach Fernmaigi"@sga;
    dcterms:isFormatOf <https://celt.ucc.ie/published/G105005/text001.html>;
    dcterms:format "application/trig" ;
    prov:asDerivedFrom <https://celt.ucc.ie/published/G105005/text001.html> .

  <#Lethlober> a foaf:Person;
               irishRel:nomName "Lethlober";
			   rel:childOf <#Fhogartaig>.

  <#Fhogartaig> a foaf:Person;
                irishRel:genName "Fhogartaig".
}
```

You will notice that we used the predicate `irishRel:genName` which
indicates that it is a name in the genative case.

This pattern repeats.  Each generation gets a URL then it is declared
to be a Person.  Then their name is added with its case then the link
to their direct parent is created.  This goes on until you reach the
end of the string.  Look at
[ciannach.trig](https://github.com/cyocum/irish-gen/blob/master/LL/ciannacht.trig)
from LL for a fully worked out example.

Hopefully, this will get you started and you can start to encode these
yourself.  There is much more to learn, of course, but this guide can
get you up and running for many of the genealogies that you will
encounter in many manuscripts.  If you have questions, please feel
free to contact the project and we would be happy to help you.
