# 1.	The need
## a.	Schema vs components

Today, @talend/ui repository has a form package. It proposes 1 api, based on json schema format. This has been done to fill tcomp/tacokit, to let the backend services control the forms with json format based document.

Json is really limited and static, and this introduces limitations in the features. To overcome  some of them, and to comply in tcomp/takokit lifecycle, we introduced triggers, to have an external entry to do custom actions (change of schema, dynamic/async validation, change of suggestions, …). But the implementation is really hard to maintain and synchronize. For example validation has 3 entry points:
* (backend) Json Schema: static validation on single elements
* (frontend) Component custom validation props: complex single element validation
* (frontend/backend) Trigger: static/async validation on global/single element(s)

The result is that
* Frontend developers struggle to create frontend-only forms, writing tons of json instead of components, without being able to fulfill complex cases
* Backend developers struggle too, trying to implement complex validations with json and UIForm limited features.

We need to open this implementation, to let frontend developers write their custom/complex use cases, and have a validation format flexible enough, that we can convert to the open implementation.


## b.	Complex use cases examples

(TODO)

# 2.	External libs

@talend/react-forms has a custom implementation. The json schema is present at every level of the implementation, from top level form to widget internal code. It’s very hard to extract the schema part to a top level to allow developers to use the widgets as components.
A better and less costly solution would be to base the implementation on an existing library. The developers would be able to use the library (or the wrapper on it), and backend users would still be able to use our custom schema layer on top of it.

## a.	Candidates

*Github criteria*

| |Github stars|Maintained|Contributors|Issues|
|---|---|---|---|---|
|Formik|19.1k|By @jaredpalmer|268|376|
|React-hook-forms|4.2k|By @bluebill1049|38|1|

*Bundle criteria*

| |Weekly dl|Size|Dependencies|
|---|---|---|---|
|Formik|307k|12.6kB|9|
|React-hook-forms|30k|5.2kB|0|

## b.	Scenarios

# 3.	Tests
## a.	Scenario B1: simple form
## b.	Scenario B2: Custom widget
## c.	Scenario V1: simple validation
## d.	Scenario V2: async validation
## e.	Scenario V3: complex validation
## f.	Scenario A1: conditional require
## g.	Scenario A2: conditional rendering

# 4.	Json Schema to lib