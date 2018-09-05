# Introduction

The UI repository provides many components which support translations.
Current translations are handled by different people under a different workflow (not aligned with dev workflow of UI)

# Tool

We use [i18next](https://www.i18next.com/) as the main tool to manage translations.

We use [locales branch](https://github.com/Talend/ui/tree/locales) to store the translations.

In each release note we will add a `Translation` chapter that give the URL to use + history of the translations

In a short term translation team will have a remote tool so we will be able to automate some of the manual tasks.

# Worflow

Extraction of UI messages: `yarn run extract-i18n`
This command extract the translation into `i18n` folder.

Send them to the translation team.

Once you got the result commit it into the `locales` branch.
Tag the `locales` branch using `locales-x.y.z` where x.y.z is the UI corresponding version.
So we can script the download of this resources into each webapp.

In app you should add in your build script a curl command to download a given version of the translations so you don t put those resources in the repository.