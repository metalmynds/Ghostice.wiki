Welcome to the Ghostice wiki!

Ghostice is a open-source framework designed to make the automation of the Windows .net platform, easier, faster and more stable.

With Ghostice you can automate any WinForms Application with no source code required, currently tested against .net 4.0 & .net 4.5 (must not be obfuscated).

Ghostice project follows the design of the well respected WebDriver project. 

Read on for the full story or look at [[Setup Guide|Setup Guide]].

It was born partly out of the frustration with being stuck with only commercial toolsets that inspired the original Selenium project. The actual approach similar in thinking rather than automate from the outside with automate from within.

Ghostice works by loading the SUT (system under test) inside a separate AppDomain within the Ghostice server, an automation proxy a.k.a. the AutomationAvatar class is then responsible for communicating with windows of the SUT directly.

This may sound more complicated that it actually is and no coding is required for the AutomationAvatar, nor do we have to change the way the SUT's code, instead we send ActionRequest's and receive ActionResult's from the Ghostice Server.

Even that you don't have worry about when testing, the project is built on best automation practice and hence the WOM or Window Object Model is at the heart.

Not heard of WOM's or the Window Object Model?

In web testing it has become the standard approach to use POM's or Page Object Model pattern, to encapsulate how a web page is structured and how to perform actions upon it .e.g. the Login Page usually has a method called Login(Username, Password) as it is a common action to perform.

These page models when put together express a common structure and basic flow of the SUT, helping to understand both context and action.

The Window Object Model is a direct analogy of the POM and is even implemented in a similar style using attributes to decorate the window model, providing the location of each control.