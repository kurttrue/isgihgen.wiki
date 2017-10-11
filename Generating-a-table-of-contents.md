**So, as I see it,** the problem that an epub generating application needs to solve is the creation of the metadata. Right? Because the content presumably already exists in some form that can be marked up in a way that makes sense to the application.

All sorts of high level bibliographic data that the application needs (title, author, date of publication, ISBN) can be parsed out of those content files, right? Because the contents are all formatted as xhtml.

And if the application can find those high level bibliographic data in the content files, does that mean it can find table of contents data in there too? And could it build table of contents data "on the fly" by parsing the content file or files? Well, sure it can. Because the table of contents (the file called `toc.ncx`, in our example) mostly consists of a lot of references to id attributes inside the contents.

So, for example, if the preface of the _Moll Flanders_ epub appears in the file `./CONTENTS/contentfilea.xhtml` with a heading that looks like this:

        <h4 id="preface"><b>THE AUTHOR'S PREFACE</b></h4>

…then the table of contents file will include an entry that looks like this:

         <content src="CONTENTS/contentfilea.xhtml#preface"/>
Well, that makes things easy, right? I can just make my application look for id attributes that consist of "preface" or "introduction" or begin with the text string "chapter." Hmmm… but what if I need to mark up the epub version of _King Lear_? Then I guess my application would have to look for id attributes that start with "act" and "scene." Oh, but what if I'm marking up the epub version of Virgil's _Aeneid_? Or the California _Vehicle Code_? Or the speeches of Susan B. Anthony? Or your grandmother's recipe book?

Hmmm… well, I suppose the application could look for `id` attributes that begin with "stanza" or "section" or "amendment" or "speech" or "soupsandstews," and it could employ a controlled vocabulary that would require all content to be organized in such a way as to conform to a certain fixed number publication types corresponding to particular table of contents templates.

It _could_ do that, but that would be really _dumb_. So, instead of relying on the `id` attribute to find out what belongs in the table of contents, the application looks for a key-value pair tucked inside of a title attribute. So, for example, the heading for the preface of _Moll Flanders_ would look like this:

         <h4 title="navcategory=chapter" id="preface">THE AUTHOR'S PREFACE</h4>

So now the value of `id` can be any text string that uniquely identifies the `id` attribute's parent element, and the key-value pair in the `title` attribute tells the epub generator that this heading represents an entry in the table of contents (a `navPoint` in epub parlance), and that the level of the `navPoint` is `chapter`.