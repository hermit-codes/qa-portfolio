# DEF-001 — Two of Three Images Fail to Render

## Defect Details

| Field | Value |
|---|---|
| Application | The Internet |
| Feature | Broken Images |
| Execution date | 2026-12-20 |
| Browser | Google Chrome |
| Browser version | Not recorded |
| Operating system | Not recorded for execution |
| URL | https://the-internet.herokuapp.com/broken_images |
| Severity | Low |
| Proposed priority | Low |
| Status | Verified training defect |
| Evidence source | Learner-reported |

## Preconditions

- Application is accessible.
- Google Chrome is available.
- No authentication is required.

## Steps to Reproduce

1. Navigate to https://the-internet.herokuapp.com/.
2. Click the Broken Images link.
3. Observe the three displayed images.

## Expected Result

All three images should render successfully without
broken image indicators, assuming conventional
production-quality requirements.

This is a simulated production expectation, not
the actual specification of the training page.

## Actual Result

Two of the three images fail to render.

The third image renders and appears to be a
placeholder image.

## Reproducibility

| Attempt | Result |
|---|---|
| Initial investigation | Failure observed |
| Refresh 1 | Same two images broken |
| Refresh 2 | Same two images broken |
| Refresh 3 | Same two images broken |

Reproduction rate: 3/3 controlled refresh attempts.

## Technical Investigation

Diagnostic tool: Chrome DevTools Network panel.

| Resource | HTTP Status | Interpretation |
|---|---:|---|
| asdf.jpg | 404 | Not Found |
| hjkl.jpg | 404 | Not Found |
| avatar-blank.jp | 200 | OK |

Resource names are preserved as reported.
The exact successful image filename remains unverified.

### Immediate Technical Cause

The two affected image requests return HTTP 404
responses, preventing successful retrieval of
the requested image resources.

### Underlying Root Cause

Not established.

Incorrect resource paths or missing files are
possible explanations, but neither has been verified.

## Severity and Priority Rationale

Severity: Low.

The failure has limited visual impact within
the isolated training page.

Severity could increase if the affected images
convey essential product information or support
critical business workflows.

Proposed priority: Low.

No critical business workflow was demonstrated
to be blocked. Actual remediation priority would
depend on business requirements.

## Potential Business Impact

Broken images may negatively affect visual quality,
usability and customer confidence.

## Proposed Resolution

Investigate the failing resource paths and
resource availability.

Ensure valid image resources are available and
referenced correctly in a production application.

This is a proposed remediation direction,
not a verified implementation fix.

## Retest Criteria

If a production-equivalent fix were implemented:

- All three intended images should render.
- Image resources should be retrieved successfully.
- Broken image indicators should not appear.
- Correct behavior should persist after refresh.

No fix or post-fix retest has been performed.

## Evidence Limitations

- Results are learner-reported.
- Screenshots were not captured.
- Network logs were not exported.
- Browser version was not recorded.
- Exact successful image filename was not verified.
- Underlying root cause was not established.
- Formal production requirements were unavailable.

## Training Context

The Broken Images feature intentionally demonstrates
image-rendering failures.

This report documents an observed training defect
against a simulated production expectation.

It is not an unexpected production incident or
a submitted upstream defect report.

## Review Status

Peer-reviewed using AI assistance.

Actual execution and technical observations
were supplied by the learner.
