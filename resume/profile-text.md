# Text for the GitHub profile and LinkedIn

Copy from here. Nothing in this file is published until you paste it somewhere.

## GitHub profile README

Goes in a repository named exactly `sudha-bhavi` (a public repo with this name shows its README on your profile page).

```markdown
### Hi, I'm Sudharani Bhavi

Senior .NET engineer in Cincinnati, OH. 6+ years building enterprise and healthcare systems: remote patient monitoring microservices, eCQM/HEDIS reporting, Transitional Care Management and HIPAA-compliant APIs on Azure and AWS.

**Things I've built**

- **[VeilGate](https://github.com/sudha-bhavi/veilgate)** ([90-second demo](https://youtu.be/4_N9H2Wub1o)) – a multi-tenant gateway that masks PHI before text reaches a language model. .NET 10, React, PostgreSQL with row-level security, Kafka, MFA and a hash-chained audit log. I ran my own penetration tests on it and fixed the five flaws they found, each with a regression test. Synthetic data only; not deployed.
- **[ChartTrail](https://github.com/sudha-bhavi/charttrail)** – a FHIR R4 patient timeline and search API over synthetic Synthea data. .NET 10, PostgreSQL, React and TypeScript, with integration tests against a real PostgreSQL container. Synthetic data only; not a certified FHIR server and not deployed.
- **[CareerCopilot](https://github.com/sudha-bhavi/careercopilot)** – a job-search workspace: a drag-and-drop application board with follow-up reminders, a resume-to-job-description skill matcher, and a city job search that ranks open jobs against your resume. .NET 10, PostgreSQL, React and TypeScript, with JWT sign-in and GitHub Actions CI.
- **[JobTracker](https://github.com/sudha-bhavi/JobTracker)** – a full-stack job application tracker (ASP.NET Core API and JavaScript UI), completed and deployed.
- **[Portfolio](https://sudhabhavi-portfolio.netlify.app/)** – React, Vite and Tailwind, deployed on Netlify.

**Stack:** C#, .NET 8/9/10, ASP.NET Core, React, TypeScript, SQL Server, PostgreSQL, Redis, Kafka, HL7 FHIR R4, Docker, Azure, AWS, GitHub Actions

[Portfolio](https://sudhabhavi-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/sudharani-bhavi-cincinnati/) · sudhabhavi383@gmail.com
```

## LinkedIn: project entry (Profile, Add section, Projects)

- **Name:** VeilGate
- **Dates:** Jun 2025 – present (or the months you worked on it)
- **Link:** https://youtu.be/4_N9H2Wub1o (demo video; put the GitHub link https://github.com/sudha-bhavi/veilgate in the description, and add the video under Featured too)
- **Description:**

> A multi-tenant gateway that masks PHI before text reaches a language model, built as a security and architecture project. .NET 10 API and React console on PostgreSQL with row-level security, a transactional-outbox Kafka pipeline, MFA, and a hash-chained audit log. CI runs build, tests, dependency audit and secret scanning. I ran my own penetration tests against it and fixed the five flaws they found (races on one-time codes, refresh-token rotation and account lockout, a server error on bad input, a missing security event), each with a regression test. Synthetic data only; not certified for real PHI and not deployed.
>
> Skills: .NET, C#, PostgreSQL, Apache Kafka, React, Docker, GitHub Actions, Application Security

- **Second entry, JobTracker:** "Full-stack job application tracker: an ASP.NET Core API and a JavaScript UI, completed and deployed." Link: https://github.com/sudha-bhavi/JobTracker (add the live address if you want it shown).

- **Third entry, ChartTrail:**
  - **Dates:** Nov 2026 – Dec 2026 (taken from the repo's first and latest commits; change them if you started earlier)
  - **Link:** https://github.com/sudha-bhavi/charttrail
  - **Description:**

> A FHIR R4 patient timeline and search API over synthetic Synthea data. A .NET 10 API imports patient bundles into PostgreSQL and serves FHIR-style search that returns searchset Bundles and OperationOutcome errors, plus a CapabilityStatement at /metadata. A React and TypeScript app shows each patient's visits, medications and lab results on one timeline with a lab trend chart. Integration tests run against a real PostgreSQL container, and CI runs on GitHub Actions. Synthetic data only; a portfolio project, not a certified FHIR server, and not deployed.
>
> Skills: .NET, C#, HL7 FHIR, PostgreSQL, React, TypeScript, Testcontainers, GitHub Actions

- **Fourth entry, CareerCopilot:**
  - **Dates:** Nov 2026 (taken from the repo's commits, 4 to 11 Nov 2026; change them if you kept working on it)
  - **Link:** https://github.com/sudha-bhavi/careercopilot
  - **Description:**

> A job-search workspace: a drag-and-drop application board with follow-up reminders and a dashboard, a resume-to-job-description skill matcher, and a city job search through the Adzuna API that ranks open jobs against a pasted resume, with one-click save to the tracker. .NET 10 minimal API with EF Core and PostgreSQL, JWT sign-in with login rate limiting, and a React and TypeScript UI. Packaged as a single Docker image, with xUnit tests and GitHub Actions CI.
>
> Skills: .NET, C#, Entity Framework Core, PostgreSQL, React, TypeScript, REST APIs, Docker, GitHub Actions

## LinkedIn: About, one extra line

> Recently built and security-tested VeilGate, a PHI-masking gateway for language models, built ChartTrail, a FHIR R4 patient timeline and search API, built CareerCopilot, a job-search workspace that ranks open jobs against a resume, and shipped JobTracker, a full-stack job application tracker.

## LinkedIn: headline (optional)

> Senior .NET and Full-Stack Engineer | .NET, React, Azure, Kafka
