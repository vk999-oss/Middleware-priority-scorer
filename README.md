# Middleware Priority Scorer

**Live demo:** https://vk999-oss.github.io/middleware-priority-scorer/

A planning tool for middleware teams. You load a system inventory, and the tool shows what to upgrade, automate or move to containers first, with the reason for every score.

For each system it produces:

- **A priority score (0–100)** from four factors: business impact, vendor support status, repeat incidents and manual hours.
- **A next step:** upgrade, automate, find root cause, move to OpenShift, automate later, or keep and monitor.
- **A container readiness check,** kept separate from the score, because being ready to move does not make a system urgent.

It also includes an IBM MQ to SWIFT message path with first checks for each part, a queue manager health view, and a 90-day plan built from the ranking.

![Ranked work](ranking.png)

## The problem it solves

A middleware team always has more work than time: versions reaching end of support, manual builds, repeat incidents and plans to move to containers. The order of work is often set by the loudest request or the latest outage. This tool makes the order visible and repeatable, so the team can see why something comes first and challenge any score.

---

## How to use it

### 1. Open the tool

Open the live demo, or download this repository and open `index.html` in any browser. There is no install, no server and no build step.

**It works fully offline.** It loads no outside fonts, libraries or services, so it also runs on an internal web server with no internet access. No data leaves the browser.

### 2. Load an inventory

![Load screen](load-screen.png)

Choose one of three ways:

- **Load sample file:** 14 fictional systems.
- **Choose a CSV file:** for example `sample-inventory.csv` from this repository.
- **Paste rows** in the same format.

The rankings, findings and plan fill in as each row loads.

### 3. Inventory format

```csv
name,product,version,servers,impact,incidents,hours,automation,localfiles
Client portal,Tomcat,8.5,8,4,5,18,none,no
Wire payments hub,IBM MQ,9.2,6,5,4,14,partial,yes
```

| Column | Meaning | Values |
|---|---|---|
| name | System name, unique | Text |
| product | IBM MQ, Tomcat, JBoss EAP, WebSphere, Liberty, SWIFT | Text |
| version | Product version, such as 9.3 or 8.5.5 | Text |
| servers | Number of servers | 0 or more |
| impact | Business importance | 1 to 5 |
| incidents | Incidents in the last 90 days | 0 or more |
| hours | Manual hours a month | 0 or more |
| automation | How much of the build is scripted | none, partial, full |
| localfiles | Keeps files on the server's own disk | yes, no |

### 4. Read the four tabs

| Tab | What it shows |
|---|---|
| Ranked work | Systems from highest score to lowest. Open one to see the points behind its score, edit its numbers, or change the weights with the sliders and presets. |
| MQ and SWIFT | The path of a payment message from the application to the SWIFT network, the job of each part, what goes wrong and the first check. Also sample queue manager findings and SWIFT dates to plan around. |
| 90-day plan | Listen and collect, score together, then deliver and measure on the first two pilot systems. |
| Scoring rules | Every rule and every vendor support date, with source links. |

![MQ and SWIFT](mq-swift.png)

---

## How the score works

Each factor is scored from 0 to 10, then weighted:

```
score = 10 × (w1·f1 + w2·f2 + w3·f3 + w4·f4) / (w1 + w2 + w3 + w4)
```

| Factor | Rule |
|---|---|
| Business impact | Impact rating × 2 |
| Support status | Ended: 10. Ended with extended cover available: 8. Ends within 180 days: 6. Within a year: 4. Not on file: 3. Otherwise: 1 |
| Repeat incidents | 2 points per incident in 90 days, up to 10 |
| Manual hours | 1 point per 2 hours a month, up to 10 |

The default weights are 3, 3, 2 and 2. There is no machine learning, so anyone can check a score by hand.

The 90-day plan picks pilots from the highest-scoring systems that need an upgrade or automation, and never picks a system rated 5 for impact. The method is proven on lower-risk systems first.

![90-day plan](plan.png)

---

## Vendor support dates

Checked December 2026. Each date links to its source on the Scoring rules tab.

| Product | Status |
|---|---|
| IBM MQ 9.2 | Standard support ended September 30, 2025; extension available |
| IBM MQ 9.3 | Support ends September 30, 2027 |
| IBM MQ 9.4 | Supported |
| Tomcat 8.5 | Support ended March 31, 2024 |
| Tomcat 9.0 | Support ends March 31, 2027 |
| Tomcat 10.1 | Supported |
| JBoss EAP 7.4 | Full support ended June 30, 2025; extended support available |
| WebSphere 8.5.5 and 9.0.5 | Supported, no planned end date |

## Limits

- The sample inventory and queue manager readings are fictional.
- The time saved by automation is an adjustable assumption (50% by default). Replace it with measured results.
- Engineer workload, licence cost and change freezes are not scored. Agree those with the team.
- Changes are saved in the browser only.
- Do not load confidential data into a copy of this tool your organization has not approved.

## Built with

Plain HTML, CSS and JavaScript in a single file, designed by the author and built with the help of AI tools.

## License

MIT
