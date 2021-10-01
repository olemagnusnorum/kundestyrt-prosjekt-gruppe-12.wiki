To add the environment variables to all future test evironments, go to:
- Run | Edit Configurations | Edit configuration templates | Gradle

From there, add the environment variables.
Remove all Gradle run configurations that were made before editing the template.
Rerun the test. It should now have access to the variables.