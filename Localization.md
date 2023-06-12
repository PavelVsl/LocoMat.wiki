# Localization Process

The localization process in LocoMat involves parsing the source code to search for localizable strings and creating resource files for storing the localized versions. This section provides an overview of how LocoMat handles the localization process.

## Parsing Source Code

LocoMat starts by parsing the source code files of your Blazor Razor components. It scans these files to identify any strings that need to be localized. This includes text labels, error messages, button names, and any other string literals that should be translated.

## Identifying Localizable Strings

During the parsing phase, LocoMat identifies the localizable strings by analyzing the syntax and context in which they appear. It takes into account various scenarios, such as plain text strings, strings concatenated with variables, and strings passed as parameters to component properties or methods.

## Creating Resource Files

Once the localizable strings are identified, LocoMat creates resource files to store the translations for different languages. By default, the resource file is named `SharedResources.resx` and is located in the `Resources` folder of your project. However, you can customize the resource file name and location through LocoMat's command-line options.

Each resource file contains key-value pairs, where the keys correspond to the original string literals, and the values represent their translated versions. LocoMat automatically generates these entries based on the identified localizable strings.

## Updating Resource Files

As you make changes to your source code and introduce new localizable strings, LocoMat can update the existing resource files to include these additions. It intelligently merges the new strings with the existing translations, ensuring that previously translated strings are preserved.

## Localization Workflow

The localization workflow with LocoMat typically involves running the `localize` command, specifying the project file and resource file options. LocoMat then processes the source code, creates or updates the resource files, and generates the necessary scaffolding code for localization.

## Conclusion

LocoMat's localization process aims to simplify the localization of Blazor Razor components by automating the identification of localizable strings and providing a streamlined workflow for managing translations. By leveraging LocoMat, developers can save time and effort in the localization process, enabling them to create multi-language applications more efficiently.

## Samples


