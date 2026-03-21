TinyMCE module documentation, work in progress...

![Format settings section](https://github.com/backdrop-contrib/tinymce/assets/842066/57c1986e-4bfe-4028-a70c-c4d48a60151a)

## Editor profiles

A profile is a defined template of available editing options and buttons.

Most settings ship with profiles. These profiles are JSON files, exportable with the Configuration manager on /admin/config/development/configuration/single/export.

Select _Configuration group_ - _Editor profiles_ and the _Configuration name_ of profile to export.

By default this module ships with three profile variants: Default, Full and Small.

![All three profiles for comparison](https://github.com/backdrop-contrib/tinymce/assets/842066/f4d31e91-9f6a-44ca-932f-cecff808b2e5)

## Profile builder

New profiles can get created on admin/config/content/tinymce-builder (Configuration / Content authoring / TinyMCE profiles).

![Profile builder form](https://github.com/backdrop-contrib/tinymce/assets/842066/08175b94-9643-49b0-b5c8-e0d724959688)

## Why does this module separate format settings and editor profile?

TinyMCE provides _lots_ of options to control its appearance and behavior. Way too many to get handled in a settings form.

Reducing the settings available on admin/config/content/formats/FORMAT to only profile, skin and content CSS helps to not overwhelm admins with too many (possibly irrelevant) options. Not everyone want's to dive into the details, and the format settings form already has many things to keep an eye on.

Reducing the settings available in the builder to only menubar (on/off), autoresize (on/off) and toolbar buttons provides enough flexibility to customize according to the most common use-cases. Still without overwhelming with options.

## Customization beyond profile builder

For admins, who really want to adjust all the details, the JSON profile file provides full control.

For example, if you want to enable the toolbar_sticky option, you would edit the relevant json config file and add this:

<img width="369" height="153" alt="sticky toolbar" src="https://github.com/user-attachments/assets/bf26cfd0-d319-43f7-bdc3-7415cfb8084b" />

However, if you customized your profile in code, it's not recommended to use the admin form on admin/config/content/tinymce-builder/YOURPROFILE/edit, as it might override or drop some adaptions.

For PHP coders there's hook_tinymce_options_alter(), which gives full control over every aspect, loaded plugins, appearance, behavior... To use any of the hundreds of available TinyMCE library options to make your editor a perfect fit for every possible use case.