# Ledger Summary

A small Python script that reads rows from a database and writes a weekly summary report as a CSV file. It reads a few settings from the environment and keeps the
rest of the code small and easy to follow.

## Install

Clone the repository and install the dependencies with your package manager.

## Usage

Run the main entry point from the repository root.

## Configuration

The access token is read from the `LEDGER_SUMMARY_TOKEN` environment variable,
and the endpoint from `LEDGER_SUMMARY_ENDPOINT`.
