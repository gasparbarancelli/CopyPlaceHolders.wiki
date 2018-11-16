Copy text by replacing variables with placeholders.

Create a file named placeHolders.properties inside the resource folder.

When you select any text in the IntelliJ editor and use the 'Copy Place Holders' action, the selected text variables that have been added in the property file quoted above will be overwritten, and the replaced text will be copied.

To add a variable use the following expression ${VARIABLE_NAME}.

Example:

In the placeHolders.properties file, add the following property.
name = Gaspar

In the IntelliJ editor add the following text
My name is ${name}

After adding the variable and text select the text and press the atacle Ctrl + Alt + C, or in the context of the menu select the option 'Copy Place Holders'.
