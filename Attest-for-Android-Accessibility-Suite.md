Attest for Android is Deque's Accessibility tool suite for the Android Mobile Development Platform.

Attest for Android is an **Automated Accessibility Analysis** library that can be integrated by your Development Team to support accessibility as a foundation of your **Development Processes**.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/docs/docs/images/code_example_simple_test.png">
  <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/docs/docs/images/code_example_simple_test.png" width="600" alt="Screenshot of an example Code test.">
</a>
</p>

It can also be used, along with the **Attest for Android Desktop Client** and **Accessibility Service**, to analyze your applications at run time by your **QA/Accessibility Teams**.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/48096b09/docs/images/desktop_client_and_emulator.png">
    <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/48096b09/docs/images/desktop_client_and_emulator.png" width="90%" alt="Desktop client and emulator" />
</a>
</p>

### We're Here to Help

If you have problems getting started with this project, please post an issue to this repository!

## Runtime Accessibility Analysis

Connect your device/emulator to our Desktop Client and analyze any screen from your live application. Highlight any detected error uncovered by the analysis for clarity. The highlight occurs in the Screenshot on the Desktop Client, so once you do an analysis, you don't need to remain connected to your device to explore your results.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/2ea2c257/docs/images/error_highlight.png">
    <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/2ea2c257/docs/images/error_highlight.png" width="70%" alt="Highlighted active views error" />
</a>
</p>

## Collaborate with Screenshots that Include View Information
- Provided with screenshots taken of your application.
- Explore Accessibility Focusable Elements as you hover the screenshot.
- Access accessibility hierarchy as a traversable document.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/8ad9322b/docs/images/xml_hierarchy.png">
    <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/8ad9322b/docs/images/xml_hierarchy.png" width="90%" alt="XML Hierarchy for active views violation" />
</a>
</p>

Try out a demo! 
- Open your developer tools (Cmd + Option + I) after opening the link in the next bullet point.
- To explore the hierarchy, [INSERT LINK] open this link and resize your viewport so the image looks proportionate.

## Use our Automated API to add Accessibility to your Continuous Integration Process
Utilize our automated testing API to get accessibility results from your UI Tests. Then within your tests you can
- Throw Exceptions for Critical Failures.
- Simply print out an Accessibility Report for that View.
- Only raise failures on certain Checks or Views. 
- Approach remediation at your organizations pace.

<p align="center">
<a href="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/docs/docs/images/code_example_simple_test.png">
  <img src="https://cdn.rawgit.com/dequelabs/Deque-University-for-Android/docs/docs/images/code_example_simple_test.png" width="600" alt="Screenshot of an example Code test.">
</a>
</p>

### Rules
| Rule Name      | Accessibility Tool | Success Criteria | App Version |
|----------------|--------------------|------------------|-------------|
| [Active Views](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#active-views---critical---wcag-20-412)   | All                | WCAG 4.1.2       | 1.1         |
| [Color Contrast](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#color-contrast---serious---wcag-20-143) | All                | WCAG 1.4.3       | 1.1         |
| [Edit Text](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#edit-text---minor---best-practice)      | TalkBack           | Best Practice    | 1.1         |
| [Image Views](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#image-views---critical---wcag-111)    | TalkBack           | WCAG 1.1.1       | 1.1         |
| [Informative Views](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#informative-views---critical---platform-violation) | TalkBack        | Platform Violation| 1.1         |
| [Labels](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#labels---critical---platform-violation)         | TalkBack           | Platform Violation| 1.1         |
|[Nested Active Elements](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#nested-active-elements---critical---wcag-20-211)          | Switch Control | WCAG 2.1.1  | 1.1         |
| [Touch Target Size](https://github.com/dequelabs/Deque-University-for-Android/wiki/Rules-Engine/#touch-target-size---serious---platform-violation) | All           | Platform Violation      | 1.1         |
