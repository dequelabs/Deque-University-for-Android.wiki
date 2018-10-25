For **advanced users** it may be better to utilize a browser and parsing results manually than viewing them in the Desktop Client. You should still utilize the Desktop Client to initiate the connection to the device, but after that you can use your browser (or Curl, or whatever mechanism) to utilize the following endpoints.

## [api/screenshot.html](http://localhost:48485/api/screenshot.html)

Fetches a screenshot with view hierarchy information.

### Useful For

- Saving and sharing information with other members of your team.
- Debugging Accessibility Issues utilizing your browsers Dev Tools.

## [api/audit](http://localhost:48485/api/audit)

Fetches JSON results in a form useful for Auditing purposes. Contains a detailed list of violations along with total issue counts, scanned nodes, passes, etc.

### Useful For

- Continuous Integration testing where Audits and Compliance are the main goal.
- Debugging confusing reports. The issue counts summaries help you see how many views were scanned. These numbers being significantly lower than expected would indicate interesting rendering issues.

## [api/results](http://localhost:48485/api/results)

Fetches JSON results in the standard format.

### Useful For

- Remediating issues quickly.
- Contains a lot of information per issue.
- Does not contain summary info.