# Overview of Possible Steps for new contributor
*(THIS is a VERY rough first draft)*
* if just contributing a completely new section and less interested in more effort or continued editing, then perhaps just send us a file in markdown or other format that can be changed to markdown.
* in some cases, one could also edit from a github web page, if have an account.

If interested in more extensive work and robust editing, then  
* Have an account on GitHub
* Download Git, Github Desktop (the latter is an excellent GUI interface that allows you to pay attention to writing  without being distracted by paying close attention at command line
* Download Atom editor (or similar) ( Atom is an excellent editor with ties to GitHub, as well)
* (possibly, install pandoc, esp. if will be drafting in something other than markdown)
{Provisional idea, But TBA TODO }
* fork a branch of textbook to your repos. TBA -- possibly from 'nextrelease' branch, if adding new content.
   * if editing, error-correcting, or similar to *existing* content, then maybe TBA 'release.x.x.' or named edition, etc.
   * avoid master branch, please.
* create a working branch from this fork in your repo 
   *(best practice often is create a new, temporary branch for each new feature
   * in this case, a new branch for a section, new idea on organizing content, etc)
* after happy with your additions in this working branch, update the nextrelease branch wit contributions of others, then merge into this your fork of TBA newvers branch. 
   * if successful merge, then consider cleaning up/deleting this temporary working branch.
* After happy with your draft, make a pull request to merge into the the textbook repo nextrelease. 
* This pull request initiates a discussion and allows us to add your draft.
* At some point, all the contributions will be merged by us and "released" (as in draft 0.8, draft 0.9, candidate first edition, first edition, first edition with fixed errors, 2nd edition, etc.
* Rinse and repeat. Once stable, a goal would be release a new edition every year, and during that year new contributions would be added to a nextrelease branch.

* if your primary interest is just modifications to a few files to suit your needs for a specific course, then maybe the pull requests or similar are not even needed. However, learning about versioning has intrinsic value as a writer outside of this collaboration  



