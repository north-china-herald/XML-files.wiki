# North China Herald - How To

## Digitization

### Stage 1 - Microfilm Instructions

### Stage 2 - Image Stitching

### Stage 3 - Storage

## OCR Processing 

### Stage 1 - Setting up and Running OCR

### Stage 2 - Verifying OCR

## XML Creation

### Stage 1 - Template
'<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/dig-eg-gaz/resources/master/out/egSchema.rnc" type="application/relax-ng-compact-syntax"?>
<?xml-stylesheet type="text/xsl" href="dig-eg-gaz.xsl"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
    <teiHeader>
        <fileDesc>
            <titleStmt>
                <title level="m" type="main">North China Herald</title>
                <title level="m" type="sub">An encoded transcription</title>
                <principal>Zachary Reddick</principal>
            </titleStmt>
            <editionStmt>
                <edition>
                    <date when="2017-01-09">January 9, 2017<!-- Enter today's date --></date>
                </edition>
            </editionStmt>
            <publicationStmt>
                <publisher>FSU University Libraries</publisher>
                <pubPlace>Tallahassee, FL</pubPlace>
            </publicationStmt>
            <sourceDesc>
                <bibl>
                    <title>The North China Herald</title>
                    <date when="1851-01-25"><name>Saturday</name>, January 25, 1851</date>
                    <extent><measure unit="pages" quantity="3">3</measure>pages</extent>
                </bibl>
            </sourceDesc>
        </fileDesc>
    </teiHeader>
    <text>
        <body>
            <div type="page" n="1">   </div>
            <div type="page" n="2"></div>
            <div type="page" n="3"></div>
        </body>
    </text>
</TEI>'
### Stage 2 - Page 1
* Element Types: Advertisement, Item, Article
* Copy and Paste repeating advertisements as they appear on Page 1.
* When you encounter a new advertisement or other element, insert a comment and continue Copy/Pasting repeats or create a new element.
* When you encounter a table check to Copy/Paste an earlier element, if none exist create a new table in "Text" or "Author" mode.
### Stage 3 Page 2 & 3
* Element Types: Item, Article
* Create new elements from the verified OCR results.
