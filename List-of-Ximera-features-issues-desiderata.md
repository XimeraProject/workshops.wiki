
 (important topics to be moved to Issues somewhere ...?)

## Architecture / design
 * what functionality should be in ximeraLatex, what in preamble/printstyle ?
 * how to manage dependencies between Ximera-server and ximeraLatex ?

## Layout
 * (KULeuven version) not good enough on mobile/touch
 * (KULeuven version) left menu should scroll independently from right-content-page
 * (KULeuven version) hints/feedback/solutions layout/functionality changed (uses accordion now)
 * sizing of pictures c/should be improved  (\begin{image} works well in PDF, but not in HTML)
 * use of tabular should be documented/improved  (tex4ht support is getting (much) better...)

## Functionality  (ximeraLatex)
 * (KULeuven version) options were added to \answer to get an extra 'reveal answer' icon, or to suppress input and only have a 'show answer' button
 * (KULeuven version) \answer now shows the *given* answer, not the student-entered one  (to make sure we at least show a proper 'correct answer, and not something that was evaluated to be correct but is messy/incomplete, e.g with factoring polynomials, , reducing fractions or roots, ..)

## Functionality (ximeraServer)
 * persistent options/settings (now all pages are independent,  cookie-like things could remember preferences, e.g. if a menu should be collapsed or not...)
 * performance to be improved  (loading times @KULeuven are too long...)
 * popup's on hoover/click, e.g. a la wikipedia where a short definition-with-a-link pops up ...
