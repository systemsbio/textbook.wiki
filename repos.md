# Workflow --Under development
NOTES TO MYSELF, for now

Need to get to a place where all changes are made to markdown content.
Some things--like figures--may need separate blocks in markdown for latex and html export.
(see gist "markdown figures in HTML and Latex" for a template).
(see "figure conundrum" .)

one possible workflow from md to latex, then from latex to html
This flow may not be ideal as lose ALT information for the sight impaired in figure captions, for example.

so other workflow might be md files to tex and also same md files to html

for latter, could either use
HTML option #1) jekyll or similar to automatically convert perhaps via github pages.
HTML option #2) pandoc to batch convert at a person's computer

need rough equivalent of a md folder, a tex folder, and (maybe a html folder)

probably cannot put them in same repo...just consider the mess. Even I would forgot myself and start editing in all three formats willy-nilly.
Since the clashing updates would be in different formats, no easy way to gracefully merge.

so need a repo with md files that can be edited.
then, via pandoc and maybe with automation via something like makefiles, create tex files in another folder and other repo on someones machine

this md repo would also likely need to be different from the "textbook" website repo of some release/edition.
need a stable edition/release.
best to remove temptation to alter stable edition with a separate repo?
clashing updates, ambiguity of which branch in same repo to alter, etc.
(except add errata here, perhaps)

so an option might be
1) a public repo 'contents' for markdown (md) files, where drafting/editing occurs.
   * the content may need to be in subfolder(s) to preserve relative links to assets like figures, when exported.
   * how to link up and organize content in individual files is unclear
     - do we use many small files and subfolders? OR a few large files (e.g. at level of parts)?
     - a problem with the first option, is it may require three "index files" that bring in many files of three formats: md, tex, and html.
     - maintaining even one of these would be a pain, but all three might be a mess.
     - also, cannot really name the files by section (e.g. section 1.1.md, section 1.2.md, etc, as may want to move them; if name them by topic, then complexity in remembering order for index file.
     - a problem with the second option is folders add a lot of complexity in exporting, etc.

     - perhaps a workaround... a 'parts' folder and a 'collect' folder for new contributions
     - the parts folder contains longish files at level of parts etc. the "index files" that calls these would only have a few entries.
     - the workflow would be drafts for NEW material that may be useful go in 'collect' repo,
     - when ready for a new edition, these "collect" files, are PASTED into right location in files from parts folder and the collect file are deleted.
     - this workflow has a few complications, but might be useful...
     - the effect of this is minor edits go into parts folder and major additions go in collect folder.
     - the "index files" may not even need to change, at all.

   * perhaps, someday, automatically export these to web, so authors could have access to new content, even if not yet part of an release/edition

2) a private/privateish repo that accumulates latex files from pandoc and compiles it into a pdf.
   * pandoc could put the exported latex files into latex dir.
   * the latter might have a latex subfolder whose files and then 'input' into a framework

3) a textbook repo where new edition/release is made available

4) to enable this, perhaps a folder structure on a person's computer

  /book
        /assets   -- a repo for figures and binaries, currently.
                     Pulled out of contents in case need to be managed outside of usual git, due to size/bloat

        /contents -- a repo for primary documents, mainly markdown. Where editing occurs.
            /collect    folder with new/draft material to be added, may not--yet--be in properly formatted markdown
                        the latter folder would allow people to be less strict about figure captions, etc.
                        (maybe even allow for diversity of formats, esp if format plays well with pandoc)
            /stable     folder with properly formatted markdown material ready for publication in next edition
                        the content here will need to be a little more rigorous in formatting
                        title, license, toc, is *specific* to tex and html, thus not in md files
                        Also precisdef and precistoc not currently in markdown

                        preface.md
                        intro.md
                        biosys.md
                        scisys.md
                        infsys.md
                        comsys.md
                        tecsys.md
                        app1.md
                        app2.md etc.
                        sup1.md
                        sup2.md etc.
                        colophon
                        the rest of backmatter in pdf is automatically generated...some like glossary could be generated first in pdf, then made into html.



        /sib-latex -- a repo for creating the pdfs
            /texstable   folder that contains latex exports from md files in ../../contents/stable
            the /texstable/book.tex file is the main file to be complied
            (for now, when early in draft  may include markdown files in rough drafts via markdown package
                 and input via ../contents/collect/filename or similar)

        /textbook    -- a repo for online web presence for latest edition/release
            /htmlstable   folder that contains html exports from ../../contents/stable
            /pdf          folder for edition/releases of printable pdfs
                        perhaps needed only if serving from github pages
                         (but will html parts files be be too large of chunks? will need to revisit how to "chunk" the html content?)

my local pc also has folders

        /sib-research  -- a private repo in jaysnoddy acct. only for my researching a topic.
                         use /stage routinely -- use this /sib-research when still exploring and taking notes from both closed and open sources
                         This is here out of abundance of caution.
                         Occasionally contains the rough equivalent of the old-style research index cards with small quotes from copyrighted material.
                         In researching, drafting, and reducing to fair use with citations, there may temporarily be 'closed' copyrighted content that should not be available online, even if buried in an obscure and deprecated, branch of an obscure public git repo.

        /stage     -- a repo that I use to stage content to be added to /contents,
                          use /stage routinely-- use /sib-research when still exploring and taking notes from both closed and open sources
                           hides the mess of merging major, different drafts of mine in different formats, and looking at some open-licensed stuff that MAY be useful, etc.
                           may contain a lot of commits that may not be worth showing in final vers. esp. if use rebase to remove fluff when merging into /content.
                           now private, but suitable for sharing, someday, with other primary authors?
                           to allow this sharing, no temporary research notes with copyrighted notes, as in always private /sib-research
                    /ready -- a subfolder for material in /stage *ready* for inclusion in contents repo (final stage here)
                      forintro.md
                      forbiosys.md
                      forscisys.md
                      forinfsys.md
                      forcomsys.md
                      fortecsys.md

                    /source1-n subfolders for major sources (often first stage of downloaded content from my other writing or other sources)
                    /parta to partx or topicx folders for drafting / remixing content topics/parts (often second stage where it is merged and massaged, images fixed, etc.)
                    no deep nesting of folders--except maybe sources, as it screws up calling assets/figures.


        /textbook.wiki -- a repo to develop content for potential contributors


        /assetsoutside
                    for large files outside git, esp. large pdfs or images from others esp., that I do not want to clutter up github repos
                    esp. for 'unoriginal' content that is available elsewhere

        /collections subfolders in /collections will have copies--esp-git forks--
                         for other's large projects that are largely standalone
                         This is meant, in part, to support the CC-idea of collections
                         folder NOT meant for material that needs remixing
                         If simple md files, perhaps better to put into ./contents/collect/

                         Only to be used if these will not need extensive reworking organization, editing, etc.
                         This folder, itself, is not a git repo, but may contain them in subfolders
                         Mainly for supplementary chapters or sections.
                         May contain different licenses, esp non-comm.
                          as this breaks the folder depth, images and inputs may be tricky.
                          may be pandoc'ed outside of usual process
                          thus each subfolder may need md, html, pdf, or tex subsubfolders for different content types

        /sib-collect   -- a deprecated and currently empty repo with perhaps no current function?
