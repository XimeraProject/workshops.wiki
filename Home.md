Welcome to the workshops wiki!


Some points to consider (please add and or comment!) 

## Priority for workshop xv1 (5/2024): get ximeraLatex ready for CTAN
* identify the (CTAN-policy-related) problem(s) to submit the current 'master' branch version to CTAN 
  * I heard something about complex C-code ...?)
  * which texlive version(s) to support ...? KULeuven uses a recent texlive now.
* identify differences Ohio/UFlorida/KULeuven version
* identify supported/deprecated/obsolete/optional/wanted functionality. 
   * This will include a discussion on what should go in ximeraLatex (general, for *all* Ximera's, depending on Ximera-versions/releases) and what could go in a preamble.tex (per repo). 

## Agenda
 * May 3: 
 * May 6:
 * May 7:
 * May 8:

## Other things to consider/discuss

* explain/discuss some core concepts:
  * xloud: how is it supposed to work, what does exist, what is the planning?
  * gradebook: how is it supposed to work, what does exist, what is the planning?
  * xake: what are the main issues, and which ones can potentially be solved by a dockerized-xake?
  * sage: current status? (KULeuven docker image does not contain sage ..)
  * long-term support of ximeraServer: 
    * Mathjax/npm/bootstrap/... all get (very) old
    * dockerized server should make maintenance and deployment much easier
  * documentation: 
    * overview of existing author-documentation (Ohio/UFlorida/KULeuven)
    * overview of existing more technical documentation  (xloud/ximeraLatex/docker/... ?)
    * end-user documentation (if needed: could/should be self-evident, and if not repo-specific ...?)
    * FAQ/...?


## List of Ximera features/issues/desiderata
 
 (important ones to be moved to Issues somewhere ...?)

### Layout
 * (KULeuven version) not good enough on mobile/touch
 * (KULeuven version) left menu should scroll independently from right-content-page
 * (KULeuven version) hints/feedback/solutions layout/functionality changed (uses accordion now)
 * sizing of pictures c/should be improved  (\begin{image} works well in PDF, but not in HTML)
 * use of tabular should be documented/improved  (tex4ht support is getting (much) better...)

### Functionality  (ximeraLatex)
 * (KULeuven version) options were added to \answer to get an extra 'reveal answer' icon, or to suppress input and only have a 'show answer' button
 * (KULeuven version) \answer now shows the *given* answer, not the student-entered one  (to make sure we at least show a proper 'correct answer, and not something that was evaluated to be correct but is messy/incomplete, e.g with factoring polynomials, , reducing fractions or roots, ..)

### Functionality (ximeraServer)
 * persistent options/settings (now all pages are independent,  cookie-like things could remember preferences, e.g. if a menu should be collapsed or not...)
 * performance to be improved  (loading times @KULeuven are too long...)
 * popup's on hoover/click, e.g. a la wikipedia where a short definition-with-a-link pops up ...


