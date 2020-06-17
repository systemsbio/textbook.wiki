*Contents -- The primary repo for adding and editing content

/collect
  - a staging area for new contents
  - When here, move from less structured input to exact structured content in our exact format.
    - e.g. figure captions are edited to be in our desired format (see problem with figure, below)
  - create temporary working directories here, perhaps indicating topic.)
  - when the draft is relatively stable and well-formatted, then ask and do following
    1. where does file contents belong in book (which part, supplement, etc.)?
    2. where in that part should it be located?
    3. what sectioning should it have (i.e. **chapter, ***section, ****subsection, etc)?
    4. then, file contents **copied** into the right location inside longish files in /stable folder
    5. then, files a \nd working folder deleted from /collect
  - only one version of this content should exist: either in /collect or /stable

/stable
- a place for a single file for each part, each supplement, and one file for ALL appendices should reside.
- the goal is that edits would rarely happen here.
  - some reasons for editing here
    - errors, typos, poor wording, etc.
    - linking sections
    - revision for next edition (see below about a new working branch with smaller files)
- the complexity of editing large files may be reduced by 'folding' in editor
- it is hoped the former complexity is *smaller* than the complexity of trying to "index" many smaller files in the correct order in index.html files, book.tex files, and other tex files.
- trying to merge many smaller files in correct order has technical challenges in either html or tex; doing both is nuts!
- It is even possible that these index files will not change from each release/edition as the outline at part level may not change.
- If changes are needed, there are a manageable number of files to reorder in index files.
- (if doing a major reorganization for new edition/release, one may want to create a new branch and break up large files in many small files within subfolders for each part/supplement/chapter and, over time, merge and move into a new /stable folder with fewer, larger reorganized files and a flat folder structure.)


Problems with figure captions
TODO
esp. technical, ethical, legal, other issues of providing ALT content in at least one format for vision-impaired

a solution to figure captions?
TODO
