# TheEastMart

[![checks](https://github.com/RAJDAKASH/TheEastMart/actions/workflows/checks.yml/badge.svg)](https://github.com/RAJDAKASH/TheEastMart/actions/workflows/checks.yml)

A Selenium test automation framework for an e-commerce site, with a small text classifier that helps triage failures.

When a test fails, the framework passes the error message to a Naive Bayes model built with Apache OpenNLP. The model estimates whether the failure is a **valid** or an **invalid** defect.

## What's inside

- Page objects for the home and product pages
- TestNG tests, with Excel utilities for test data
- Extent HTML reports and Log4j logging
- Local Chrome runs, or a Selenium Grid in Docker

## Run it

You need Java 8 or later and Maven. From the inner `TheEastMart` folder:

**On local Chrome**

```
mvn clean test -DhubUrl="NA"
```

**On Selenium Grid** (also needs Docker)

```
docker-compose up -d --scale chrome=3
mvn clean test -DhubUrl="http://localhost:4444/wd/hub"
```

## How the classifier works

1. At the start of a run, it trains on the labelled messages in `src/main/java/com/eastmart/aipackage/en-defect-category.train`.
2. When a test fails, it prints a probability for each label.
3. To improve it, add more labelled messages to the training file.

## Limitations

- The training set is very small, so treat predictions as a demonstration.
- The UI tests run against a live website, so page changes can break their locators.
- The automatic checks on GitHub compile the project and run its unit test. They don't run the browser tests.
