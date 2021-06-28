# Templating details

The repository is configured as a dotnet-core template from which the actual 
project can be derived. 

## Installing and registering

Clone the repository to where you want to store the template. Once a location
has been selected, it is inconvenient to move it again, so choose with slight
care.

Navigate into the `src/` directory and issue `dotnet new -i ./`. Then verify
by issuing `dotnet new` and checking the output for the following line

```
Webapp based on TelegramBot and TelegramAuth         tgweb              [C#]  
```

*Warning*

Do not remove the template sources without unregistering the template first.
You will run into a world of pain because dotnet-new will keep looking for this
template and throw exceptions when invoked.

## Deriving a project

After successfully registering the template, a project can be derived like 
any other template. Just navigate into the project source directory and issue
`dotnet new tgweb`.

## Unregistering 

Issue `dotnet new -u` to obtain a list of installed templates and their
corresponding *Uninstall Commands*. Issue the uninstall command to unregister
the template. After it has been unregistered, you can delete the sources.
