# Sample data

Files you can use to try the importer. They are the same files the automated tests import, so they always match the current version. Back to the [Usage Guide](./Usage-Guide.md).

All addresses use `example.com`: the data is fake.

## Sample files

| File | Rows | What it shows |
| --- | --- | --- |
| [`contacts-small.csv`](../tests/e2e/fixtures/contacts-small.csv) | 204 | Comma-separated. 200 valid contacts, then 4 rows the importer handles on purpose: a row without an email, a row with an invalid email, a row with a date that cannot be read (`31/31/1990`), and a row that repeats the first email in different letter case. |
| [`contacts-other.csv`](../tests/e2e/fixtures/contacts-other.csv) | 5 | Semicolon-separated, with only `Email` and `Name` columns. Shows delimiter detection and a file with few columns. |

To download a file, open it and select **Download raw file**.

### Try `contacts-small.csv`

1. Open **Contacts Importer (Labs)** and select **New import**.
1. Choose `contacts-small.csv`.
1. On **Map**, the importer suggests fields by column name: Email, First name, Last name, Company name and Birthday, with contacts matched by email. `Favourite Colour` has no matching contact field and is not imported unless you map it (for example to Notes).
1. Select **Save and upload**. The upload reads 204 rows, uploads 201, skips 3 (no email, invalid email, unreadable date) and reports 1 likely duplicate.

For the steps and options, see [Import contacts](./Importing-Contacts.md).

## Generate more data

For large files, other formats (TSV, NDJSON, JSON array, Excel), compressed files (`.gz`, `.zip`), duplicates, invalid emails, empty values, custom or consent columns, use the [data generator](../tests/Kentico.Xperience.Labs.ContactsImporter.Admin.DataGenerator/README.md). It is a console tool for developers (requires the .NET SDK and a clone of this repository). The same options and seed always produce the same file.

From the repository root:

```powershell
dotnet run -c Release --project tests/Kentico.Xperience.Labs.ContactsImporter.Admin.DataGenerator -- --rows 1000 --format xlsx --duplicates 5 --invalid-emails 2 --consent-columns --out C:\temp\contacts-1000.xlsx
```

`--help` lists all options. Generated files are not committed: keep them out of the repository.

## Older versions

The package `Kentico.Xperience.Contacts.Importer` (1.0.0-prerelease-5 and earlier) used a fixed column format: `ContactGUID`, `ContactCreated`, `ContactFirstName`, `ContactLastName`, `ContactEmail`, `ContactAddress1`, `ContactMiddleName`. The files above do not work with it. Its sample file is kept in the [1.0.0-prerelease-5 source](https://github.com/Kentico/xperience-by-kentico-contacts-importer/blob/v1.0.0-prerelease-5/data/contact_sample.csv). To use the current importer, see the migration note in the [README](../README.md).

## For contributors

Keep sample data in one place: [`tests/e2e/fixtures`](../tests/e2e/fixtures). Do not add sample files elsewhere in the repository; for anything else, use the data generator. The end-to-end tests import these files, so a sample that stops working fails the tests. When you change or add a fixture, update the expected counts in [`contacts-importer.spec.ts`](../tests/e2e/admin/contacts-importer.spec.ts) and this page.
