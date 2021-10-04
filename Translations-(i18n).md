# How to request translations for a package ?

## New package for i18n

If your package doesn't already have the the talend-i18n setup, refer to this [link](https://github.com/Talend/i18n-product/wiki/How-to-add-i18n-workflow-in-a-new-repo-%3F) to add it.

## Packages with talend-i18n setup

You need to run the jenkins-doc job for sending/retrieving translations.

Refer to this [link](https://github.com/Talend/i18n-product/wiki/How-to-add-i18n-workflow-in-a-new-repo-%3F#3-send-and-retrieve-translation-files-via-jenkins) for the job details.

The `PROJECT_NAMES` in the job must be the name set in [this file](https://github.com/Talend/i18n-product/blob/master/ci/i18n-product.yaml) for your package.

Example:

| Package | PROJECT_NAMES |
|---|---|
| components | tui-components |
| containers | tui-containers |
| forms | tui-forms |
| datagrid | tui-datagrid |