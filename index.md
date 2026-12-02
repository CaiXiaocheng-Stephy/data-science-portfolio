---
layout: null
title: Cai Xiaocheng | Data Science Portfolio
description: Applied data science projects in mobility analytics, customer segmentation, and predictive modelling.
---
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta
      name="description"
      content="Data science portfolio of Cai Xiaocheng, featuring weather and Citi Bike analytics, e-commerce analysis, and customer segmentation."
    >
    <title>Cai Xiaocheng | Data Science Portfolio</title>
    <link rel="stylesheet" href="assets/style.css">
  </head>
  <body>
    <a class="skip-link" href="#main-content">Skip to content</a>

    <header class="site-header">
      <div class="container header-inner">
        <a class="wordmark" href="#top" aria-label="Cai Xiaocheng, back to top">
          <span class="wordmark-mark" aria-hidden="true">CX</span>
          <span>Cai Xiaocheng</span>
        </a>
        <nav aria-label="Primary navigation">
          <a href="#semester-project">Project</a>
          <a href="#assignments">Assignments</a>
          <a href="#approach">Approach</a>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <section class="hero container" id="top">
        <div class="hero-copy">
          <p class="eyebrow">CISC7204 / Data Science Portfolio</p>
          <h1>Cai<br>Xiaocheng</h1>
          <p class="hero-lead">
            I turn large public datasets into reproducible evidence, with clear
            methods and careful limits on what the data can support.
          </p>
          <div class="hero-actions">
            <a class="button button-primary" href="#semester-project">View selected work</a>
            <a class="text-link" href="#assignments">Explore assignments</a>
          </div>
        </div>

        <aside class="profile-panel" aria-labelledby="profile-title">
          <div class="profile-heading">
            <p class="section-label" id="profile-title">Portfolio profile</p>
            <span class="profile-year">2026</span>
          </div>
          <p>
            Data science student at the University of Macau, focused on
            analytical reasoning, data quality, and communication.
          </p>
          <dl class="profile-facts">
            <div>
              <dt>Programme</dt>
              <dd>MSc Data Science</dd>
            </div>
            <div>
              <dt>Core tools</dt>
              <dd>Python, pandas, scikit-learn</dd>
            </div>
            <div>
              <dt>Methods</dt>
              <dd>EDA, regression, clustering, validation</dd>
            </div>
            <div>
              <dt>Repositories</dt>
              <dd>
                <a href="https://github.com/CaiXiaocheng-Stephy">GitHub profile</a>
              </dd>
            </div>
          </dl>
        </aside>
      </section>

      <section class="project section-band" id="semester-project">
        <div class="container">
          <div class="section-heading">
            <div>
              <p class="section-label">Semester project / 2023 data</p>
              <h2>Weather and Citi Bike starts in New York City</h2>
            </div>
            <div class="project-meta">
              <span class="status">Completed</span>
              <span>Team 02</span>
            </div>
          </div>

          <div class="project-intro">
            <p class="research-question">
              After accounting for calendar patterns, how is daily temperature
              associated with observed Citi Bike trip starts?
            </p>
            <div>
              <p>
                The analysis combines the supplied 2023 Citi Bike release with
                NOAA Central Park weather observations. A calendar baseline is
                compared with a weather-adjusted model using HAC standard
                errors for time-series uncertainty.
              </p>
              <p>
                The result is a reproducible account of association, not an
                estimate of unconstrained travel demand or a causal weather
                effect.
              </p>
            </div>
          </div>

          <div class="metrics" aria-label="Semester project key results">
            <div class="metric">
              <span class="metric-value">35.1M</span>
              <span class="metric-label">input trip rows</span>
            </div>
            <div class="metric">
              <span class="metric-value">0.792</span>
              <span class="metric-label">adjusted model R-squared</span>
            </div>
            <div class="metric">
              <span class="metric-value">+12.9k</span>
              <span class="metric-label">estimated daily starts<br>per 10 degrees F</span>
            </div>
          </div>

          <figure class="feature-figure">
            <img
              src="assets/images/citibike-daily.png"
              alt="Line chart of daily Citi Bike starts and a seven-day mean across 2023."
              width="1440"
              height="850"
            >
            <figcaption>
              Daily starts show strong seasonality. The model therefore
              separates calendar structure from the weather association.
            </figcaption>
          </figure>

          <div class="finding-grid">
            <article>
              <p class="finding-number">01</p>
              <h3>A strong seasonal pattern</h3>
              <p>
                Daily starts rise through spring and summer, then fall sharply
                in late autumn. Temperature and trip starts correlate at about
                0.73 before model adjustment.
              </p>
            </article>
            <article>
              <p class="finding-number">02</p>
              <h3>A positive adjusted association</h3>
              <p>
                In the weather-adjusted model, a 10 degrees F higher daily
                high-low midpoint is associated with roughly 12,900 additional
                daily starts.
              </p>
            </article>
            <article>
              <p class="finding-number">03</p>
              <h3>Precipitation matters too</h3>
              <p>
                Days with measurable precipitation are associated with about
                21,725 fewer starts than dry days in the adjusted comparison.
              </p>
            </article>
          </div>

          <figure class="secondary-figure">
            <img
              src="assets/images/temperature-response.png"
              alt="Twelve small panels showing calendar-adjusted temperature associations by month with confidence intervals."
              width="1440"
              height="850"
              loading="lazy"
            >
            <figcaption>
              Month-specific views make support and uncertainty visible. Lines
              cover the central 80% of observed temperatures within each month.
            </figcaption>
          </figure>

          <div class="project-close">
            <div>
              <p class="section-label">Inspect the project</p>
              <p>
                The public repository contains the notebooks, analysis scripts,
                result tables, figures, data dictionary, and reproduction notes.
              </p>
            </div>
            <a
              class="button button-primary"
              href="https://github.com/lizhi19930671951-code/cisc7204-Class_D-Team_02-Repository"
              target="_blank"
              rel="noopener noreferrer"
            >
              Open semester project
            </a>
          </div>
        </div>
      </section>

      <section class="assignments container" id="assignments">
        <div class="section-heading assignments-heading">
          <div>
            <p class="section-label">Applied coursework</p>
            <h2>Two studies of e-commerce behaviour</h2>
          </div>
          <p>
            Both assignments use the same CC0 public dataset. The repositories
            explain the analytical choices, limitations, and reproduction steps.
          </p>
        </div>

        <article class="assignment-row">
          <div class="assignment-copy">
            <p class="assignment-index">Assignment 01</p>
            <h3>Sales and customer analytics</h3>
            <p>
              A data-quality-first analysis of 138,116 e-commerce orders. The
              study separates currencies, validates relational keys, and
              distinguishes platform scale from customer-level value.
            </p>
            <dl class="assignment-facts">
              <div>
                <dt>Comparable cohort</dt>
                <dd>61,099 completed USD orders</dd>
              </div>
              <div>
                <dt>Customer scope</dt>
                <dd>14,680 customers</dd>
              </div>
              <div>
                <dt>Core methods</dt>
                <dd>Validation, aggregation, comparative analysis</dd>
              </div>
            </dl>
            <div class="link-row">
              <a
                class="button button-secondary"
                href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/tree/main/notebooks/Assignment01"
                target="_blank"
                rel="noopener noreferrer"
              >
                Repository
              </a>
              <a
                class="text-link"
                href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/blob/main/notebooks/Assignment01/assignment-01-ecommerce-analysis.ipynb"
                target="_blank"
                rel="noopener noreferrer"
              >
                Open notebook
              </a>
            </div>
          </div>
          <figure class="assignment-figure">
            <img
              src="assets/images/assignment01-segments.png"
              alt="Bar charts comparing average realised sales and customer counts by customer segment."
              width="1288"
              height="434"
              loading="lazy"
            >
          </figure>
        </article>

        <article class="assignment-row">
          <div class="assignment-copy">
            <p class="assignment-index">Assignment 02</p>
            <h3>RFM segmentation and repeat-purchase prediction</h3>
            <p>
              A collaborative study that segments customers with K-Means, then
              evaluates six-month repeat-purchase prediction using a strict
              time-based train, validation, and test design.
            </p>
            <dl class="assignment-facts">
              <div>
                <dt>Repeat rates</dt>
                <dd>29.3% to 37.1%</dd>
              </div>
              <div>
                <dt>Held-out ROC-AUC</dt>
                <dd>0.508, weak discrimination</dd>
              </div>
              <div>
                <dt>Core methods</dt>
                <dd>RFM, K-Means, classification, calibration</dd>
              </div>
            </dl>
            <div class="link-row">
              <a
                class="button button-secondary"
                href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/tree/main/notebooks/Assignment02"
                target="_blank"
                rel="noopener noreferrer"
              >
                Repository
              </a>
              <a
                class="text-link"
                href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/blob/main/notebooks/Assignment02/assignment-02-customer-segmentation.ipynb"
                target="_blank"
                rel="noopener noreferrer"
              >
                Open notebook
              </a>
            </div>
          </div>
          <figure class="assignment-figure">
            <img
              src="assets/images/assignment02-repeat-rate.png"
              alt="Bar chart showing six-month repeat-purchase rates of 29.3, 37.1, and 29.4 percent across three cohorts."
              width="884"
              height="424"
              loading="lazy"
            >
          </figure>
        </article>
      </section>

      <section class="approach section-band" id="approach">
        <div class="container approach-grid">
          <div>
            <p class="section-label">How I work</p>
            <h2>Check the data before trusting the chart.</h2>
            <p class="approach-lead">
              Each project follows the same principle: start with validated
              inputs, make analytical choices visible, and state the boundary
              between evidence and interpretation.
            </p>
          </div>

          <ol class="principle-list">
            <li>
              <span>01</span>
              <div>
                <h3>Validate structure</h3>
                <p>
                  Check keys, duplicates, date ranges, valid measures, and
                  relationships across tables before calculating results.
                </p>
              </div>
            </li>
            <li>
              <span>02</span>
              <div>
                <h3>Choose a defensible unit</h3>
                <p>
                  Separate orders, customers, days, and currencies so totals and
                  averages answer the intended question.
                </p>
              </div>
            </li>
            <li>
              <span>03</span>
              <div>
                <h3>Evaluate honestly</h3>
                <p>
                  Report weak discrimination, uncertainty, and non-reconciled
                  data rather than selecting only favourable output.
                </p>
              </div>
            </li>
            <li>
              <span>04</span>
              <div>
                <h3>Make it reproducible</h3>
                <p>
                  Record data provenance, package versions, commands, and
                  generated evidence so another person can rerun the work.
                </p>
              </div>
            </li>
          </ol>
        </div>
      </section>

      <section class="repositories container" aria-labelledby="repository-title">
        <div>
          <p class="section-label">Public work</p>
          <h2 id="repository-title">Explore the complete analyses.</h2>
        </div>
        <div class="repository-links">
          <a
            href="https://github.com/lizhi19930671951-code/cisc7204-Class_D-Team_02-Repository"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span>Semester project</span>
            <strong>Weather and Citi Bike starts</strong>
          </a>
          <a
            href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/tree/main/notebooks/Assignment01"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span>Assignment 01</span>
            <strong>E-commerce sales analytics</strong>
          </a>
          <a
            href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/tree/main/notebooks/Assignment02"
            target="_blank"
            rel="noopener noreferrer"
          >
            <span>Assignment 02</span>
            <strong>RFM and repeat-purchase prediction</strong>
          </a>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="container footer-inner">
        <div>
          <p class="footer-name">Cai Xiaocheng</p>
          <p>Data Science Portfolio / CISC7204 / University of Macau</p>
        </div>
        <div class="footer-links">
          <a href="https://github.com/CaiXiaocheng-Stephy">GitHub</a>
          <a href="https://github.com/CaiXiaocheng-Stephy/data-science-portfolio/blob/main/AI_USE_DECLARATION.md">AI use</a>
          <a href="https://git-cds.sicc.um.edu.mo/mc65137/data-science-portfolio">Course Gitea</a>
          <a href="#top">Back to top</a>
        </div>
      </div>
    </footer>
  </body>
</html>
