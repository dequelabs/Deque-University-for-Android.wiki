Attest for Android comes along with Deque's state of the art Rules Engine. As with all of Deque's Accessibility Analysis products, the focus is on:

* Low false positives
* WCAG Accessibility Compliance
* Straightforward remediation advice

Below are descriptions, success, and failure criteria of our rules, titled as _Rule - Impact - Success Criteria_ 

## Active Views - Critical - WCAG 2.0, 4.1.2
Actionable views must have text that can be spoken by a screen reader.
### Failing Case(s):
- View must have speakable text (text attribute or content description)
### Passing Case(s):
- View has speakable text
- Parent has speakable text and is accessibility focusable

## Color Contrast - Serious - WCAG 2.0, 1.4.3
Elements containing text must have sufficient color contrast between text and background colors by WCAG 2 AA standards.
### Failing Case(s):
- View have color contrast ratio less than 3.0 (fails for any text size)
### Incomplete Case(s):
- View has a color contrast ratio greater than 3.0, but less than 4.5 (We are unable to detect “large text” in Android so manual testing is required to determine whether contrast passes for the view’s text size)
- View is of type editText (editText views are unique in that they can have hint text and text and hint text color contrast should be ignored.  TODO: we should be able to figure out whether the text we find is hint text or text)
### Passing Case(s):
- View has color contrast ratio that is greater than 4.5 (passes for all text sizes)

## Labels - Critical - Platform Violation
Views that do not have an accessible name must have an associated visible label.
### Failing Case(s):
- View does not have an associated label, either with android:text or android:labelFor
### Passing Case(s):
- View has an associated visible label using android:text
- View has an associated visible label using android:labelFor

## Edit Text - Minor - Best Practice
The entered text and the purpose of the edit text views is available to screen readers. An edit text missing a content description is a minor violation as it is generally accessible, given the view has an associated and visible label.
### Failing Case(s):
- View has a content description.  This can cause confusion for a screen reader user as the content description will disappear. 
### Passing Case(s):
- View has omitted a content description

## Informative Views - Critical - Platform Violation
- Views that have speakable text must be able to be focused by assistive technologies.
### Failing Case(s):
- View is focusable or it has a parent view that is focusable
### Passing Case(s):
- View is focusable
- View has a parent that is focusable

## Nested Active Elements - Critical - WCAG 2.0, 2.1.1
All active elements must be individually focusable.  Otherwise, users will not be able to properly interact with them.
### Failing Case(s):
- 
### Passing Case(s):
- 

## Touch Target Size - Serious - Platform Violation
Active elements must be at least a minimum size in square density pixels.
### Failing Case(s):
- View's Height or width or both are below the minimum required length by Android guideline (48x48 dp)
### Incomplete Case(s):
- View is partially or entirely offscreen
### Passing Case(s):
- View is a clickable parent (we can then assume that the parent has the same actions as the child and then we can run this rule on the parent to make sure it has the proper touch target size)
- View size is equal to or larger than the minimum required size

