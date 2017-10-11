**The EPUB standard** is like the Texas Constitution. Nobody's ever read the whole thing, but you can get a pretty good idea of what's in there by observing how it's been applied in real world situations.

So, sure, before setting out to build an epub-generating application, I read most of the important stuff in the EPUB standard, but I mostly got the hang of things by dissecting epubs that I downloaded from Project Gutenberg.

If you ever want to dissect an epub yourself, there's not much to it. An epub is just a collection of files zipped into a single file with a `.epub` extension. And when I say "zipped" I mean zipped. I'm talking about standard zip compression. So you can just unzip an epub with any zip utility. You might have to change the file extension first, depending on how persnickity your zip utility is with regard to file extensions.

A visual representation of your unzipped epub will look something like this:

          mimetype [a text file that says "application/epub+zip"]
          META-INF
            container.xml [the file that tells the epubreader where to find metadata]
          OEBPS
            content.opf [top level bibliographic data and a list of files in the zip, in xml format]
            toc.ncx [the epub's table of contents in xml format]
            CONTENTS
               cover.xhtml
               contentfilea.xhtml
               contentfileb.xhtml
               contentfilec.xhtml
               style.css
               coverimg.jpeg
               mydog.jpeg
               mycat.jpeg
    
So once I started looking at unzipped epubs, not the directory structure, but the actual file contents, I noticed that epubs typically contained a lot of redundant data, or, to use a term that you hear a lot in my line of work, I felt as if I were looking at many "views" of the same data.

For example, if you were to unzip the epub version of Moll Flanders, you would find the title (which is not really Moll Flanders, but we'll get to that later) in the file manifest (typically named `content.opf`), and in the table of contents file (typically called `toc.ncx`), and on the book's first page, which you might find in a document called `chapter1.html` or `contentFileA.xhtml` or `ax532sm@wbp*xyz.htm`.

The epub standard isn't persnickity about what you call your content files, or what you put in them, as long as they're formatted as xhtml (which can optionally refer to image, video or sound files).

So what is an epub then? It's a zipped file that contains a lot of relatively free form xhtml content (represented in the example by the `/OEBPS/CONTENTS directory`), and a some metadata files that tell the ereader how to present and navigate the content.