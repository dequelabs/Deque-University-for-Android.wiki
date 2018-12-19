Below is the obligatory competitive matrix! Seriously though, check out Attest, it's awesome. Our favorite feature is the ability to share screenshots with the Accessibility Hierarchy attached. 

|                | Attest for Android | Google Scanner | Linting Tools |
|----------------|--------------------|----------------|---------------|
| 2 Week Release Cycle| Yes           | No             | No
| WCAG Conformance | Yes            | No             | No
| No False Positives | Yes            | No             | No
| Runtime Analysis | Yes              | Yes            | No
| Debugging Tools | Yes               | No             | No
| Automated API | Yes                 | Yes            | No
| Secure | Yes                 | No            | Yes
### WCAG Conformance
Deque's rules are motivated by **WCAG Conformance** and rules that are not violations are noted as **Best Practices** or **Platform** violations.

### No False Positives
Deque's philosophy for ALL of its rule engines.

### Runtime Analysis 
Analyze the state of your application as it is rendered to the user.

### Share Hierarchy
Share screenshots with Advanced Debugging information as easy as sharing a text file.

### Automated API
Run our rules in your Continuous Integration and Continuous Deployment environments. Ensure EVERY build ships with a baseline level of Accessibility.

### Security
Attest utilizes a secondary client for accessing reporting information, while Google's Accessibility Scanner stores reports in on device storage. For services that get access to on screen content and save screenshots this is a security vulnerability some cannot accept.


