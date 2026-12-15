<div align="center">
  <h1>Hospital Prescription</h1>
  <p><strong>🏥 Explore doctor, patient and prescription records in a local Vaadin application.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="src/main/java/com/zufar/testtask/ui/MainUI.java">🪟 Views</a> ·
    <a href="#project-layout">🗂️ Layout</a> ·
    <a href="https://github.com/Sunagatov/Hospital-Prescription/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="pom.xml"><img alt="Vaadin 7" src="https://img.shields.io/badge/Vaadin_7-B45309?style=flat-square"></a>
    <a href="pom.xml"><img alt="HSQLDB" src="https://img.shields.io/badge/HSQLDB-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2018 project.** The instructions use the original toolchain. Use an isolated local environment.

## 🧭 Trace a sample record

Use fictional test records throughout this exercise. Create a doctor and a patient, then open the prescription form and inspect the available priorities.

| Question | Source |
| --- | --- |
| Which fields does the form collect? | [Prescription editor](src/main/java/com/zufar/testtask/ui/window/PrescriptionWindow.java) |
| How is priority represented? | [Priority model](src/main/java/com/zufar/testtask/model/Priority.java) |
| Where does the application save records? | [HSQLDB implementations](src/main/java/com/zufar/testtask/hsqldb) |

## Features

- Separate doctor, patient and prescription views.
- Forms for maintaining records and assigning prescription details.
- Prescription priorities represented by the domain model.
- Local HSQLDB persistence through JDBC DAOs.

## Stack

Java 8 · Vaadin 7.6 · HSQLDB · Maven · Jetty

## Run locally

Install JDK 8 and Maven 3, then run from the repository root:

```bash
mvn package
mvn jetty:run
```

Open `http://localhost:8080`. Keep the working directory at the repository root:
the JDBC connection uses the relative file database `db`.

## Project layout

| Location | Contents |
| --- | --- |
| [model](src/main/java/com/zufar/testtask/model) | Doctors, patients, prescriptions and priorities |
| [dao](src/main/java/com/zufar/testtask/dao) | Persistence contracts and connection management |
| [hsqldb](src/main/java/com/zufar/testtask/hsqldb) | Database-specific DAO implementations |
| [ui](src/main/java/com/zufar/testtask/ui) | Vaadin layouts and editing windows |

This repository retains the original Vaadin 7 and Jetty 8 toolchain; use the
declared Java 8 environment when reproducing the exercise.
