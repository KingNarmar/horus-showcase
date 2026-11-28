# H.O.R.U.S System

**Heavy Operations & Route Unified System.** A multi-company platform for managing heavy transport operations, built first for cement and heavy transport companies.

## The problem

Trucking companies run tractor heads, trailers, drivers and customers across many routes. Trips, expenses, driver advances and invoices end up in paper files and spreadsheets. It is slow to answer simple questions: what did this trip earn, what does this driver owe, which customer has not paid.

## The solution

H.O.R.U.S keeps the whole cycle in one system:

- Customers, drivers, and fleet (tractor heads and trailers)
- Routes and trip lifecycle with status tracking
- Trip expenses, driver advances and deductions
- Invoices, payments and customer statements
- Dashboards and PDF reports (for example the daily trips report)
- Multi-company accounts with role-based access and subscription plans

## Engineering

- **Clean Architecture.** Every feature is split into domain, data and presentation layers. The domain layer holds entities, repository interfaces, use cases and policies. Supabase is used only in the data layer, never from UI code.
- **Tested architecture.** 480+ test files, including architecture tests that check layer boundaries and critical operations.
- **CI on every change.** Formatting check, static analysis and the full test suite run in GitHub Actions, then Android and Windows release builds.
- **Database security.** Supabase PostgreSQL with row level security policies for company data isolation, and test scripts that check access with real user tokens.
- **Secrets handling.** No keys or keystores in the repository. Configuration is passed at build time and secret files are git-ignored.

## Tech

Flutter and Dart (Android, Windows), Cubit state management, Supabase (PostgreSQL, auth, storage), GitHub Actions.

## Status

Backend is built and the Android and Windows versions are near release. iOS comes later.

The source code is private. This repository is a showcase only.

Built by [Mina Bushra (KingNarmar)](https://github.com/KingNarmar), warehouse manager who builds software across industries. | [kingnarmar.com](https://kingnarmar.com)
