For Developers

When you are working on a feature for HistoryForge, you often need to add feature flags, credentials, and configurable text snippets.

HistoryForge has a system called `AppConfig`. For example, `AppConfig.mail_from` will return the default mail from address. Regardless of where that value is stored, `AppConfig` is the canonical way to retrieve that value.

There are two ways to get the value into the `AppConfig`: environment variables and admin settings.

## Environment Variables
An environment variable such as MAIL_FROM while be available to `AppConfig` as `AppConfig.mail_from`. 

To add an environment variable:
* Add it to your .env file.
* Add it to the .exampleenv file.
* Add it to the .exampleconfig file.
* Update the wiki with information about the new variable and how to generate its value.
* Make sure the variable is set on all the servers with `dokku config:set --no-restart VARIABLE=value` before deployment.

All of this should suggest that it is easy for you to create an environment variable, but difficult to see it through. Better to use the settings system.

The use case for an environment variable is if the value is needed while the Rails app is booting up, before the database is available. There is almost always a way to lazy initialize the variable so that you can get it from settings rather than the environment variable.

## Settings

On the Admin menu, there is a Settings page. Settings are displayed alphabetically by group. To add a setting, open the `db/seeds.rb` file and go for it. You can also add it in a migration, although the seeds file is also run on deployment.

```
Setting.add "'be_happy', type: :boolean, 
                         value: '1',
                         group: 'Faces',
                         name: 'Show a happy face',
                         hint: 'Allows the census page to show a happy face next to the name of the person.'
```

In the above (fictitious) statement, 'be_happy' is the name of the setting as it you would call it in code: `AppConfig.be_happy`. 

There are four types of setting:
* boolean: True or false. The example above sets the default to `true` as `'1'`.
* integer: an integer
* number: a float
* blank / string / any other value: a string of indeterminate length

Group defines which group of settings it appears on the Settings page, such as "Census Record Defaults".

Name is what shows up as the label on the Settings page form field. 

Hint shows up under the label and the input as the form hint.