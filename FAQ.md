# Why is my debugger not halting at my breakpoint?

Several factors may be contributing to this issue. Please check the following:

## 1 - Dataverse Browser Mode

Ensure you are in the correct mode in the Dataverse Browser. In the top right corner, select a mode that allows the interception of requests.

![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/dddfde03-6284-4832-bc22-cbfce83f84d6)

## 2 - Request Analysis

Check the analysis status of your request in the right pane. If the icon next to your request is a question mark, your request is not supported. Hover over the request to obtain more information on the reason. In such cases, consider opening a ticket, providing details on your request and, if possible, instructions on reproducing it on a standard Dataverse/D365 instance.
If the icon is a loop, it means that your request has been analysed.

Example of an unsupported request:
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/6e7e19cb-e560-43e6-86d5-77ad798c6697)

Example of an analyzed request:
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/06c77f74-ec55-40ed-acba-4f524cf0e16a)

## 3 - Plugins Detection
Inspect the node of your request for plugin detection. Expand the node to reveal the SDK Message name linked to your request. Further expansion will display the plugin steps associated with this message.

In the below image, the POST request on contacts has been translated into a "CREATE Contact" request. Three steps are registered with this message: two in prevalidation and one in postoperation.
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/fe936faf-1e9e-442f-a481-22840f266098)

If no steps are visible:
1. Close the Dataverse Browser, reopen it, and select your environment. Ensure that a plugin assembly is selected.

![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/1321ffee-c552-4b7f-8df0-fce8a170f04b)

2. Open the Plugin Registration Tool, connect to your environment, and confirm the existence of steps for your message and your assembly.

## 4 - Debugger attachment
Ensure that the debugger is attached. Click on the bug icon in the top right corner
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/83b6d280-4b16-4148-8122-4c1a0903c5e3)
. You should see the following popup displayed:

![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/f9c5e0b5-2ade-488c-a602-77737dd37004)

## 5 - Troubleshoot Breakpoints in the Visual Studio Debugger
Please refer to the article https://learn.microsoft.com/en-us/troubleshoot/developer/visualstudio/debuggers/troubleshooting-breakpoints.

# I am not able to debug my Custom API. I get an error message "Unable to parse: Resource not found for the segment 'NameOfMyCustomAPI'"
Your Custom API is probably private. You need to set IsPrivate to false, publish your customizations and restart the Dataverse Browser. After having finished, you can revert the value to false.
Please refer to the [custom api documentation](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/custom-api#when-to-make-your-custom-api-private) for more information.

# When I modify the source code of my plugin while running the Dataverse Browser, I am not able to continue. Visual Studio says that I must stop the process and restart.

This behavior may occur when the current frame of the stack trace is not that of the method being modified. For instance, in the screenshot below, the method is PrevalidationTaskCreate.Execute(), but the current frame is a GET() method in mscorlib.
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/edb008ad-31f6-4c33-ae8d-ce028e5b9648)


In such situations, it is necessary to step through the code until returning to the current method. At that point, modification becomes possible. Subsequently, it is crucial to instruct Visual Studio on the next relevant instruction to execute.

In the screenshot below, you can observe that the current frame of the stack trace corresponds to the method to be modified. Additionally, you may notice the change in highlighting color of the current line compared to the previous screenshot. In this situation, live edit can work.
![image](https://github.com/NicolasPrats/DvBrowser/assets/33152924/ac668c82-4351-42b6-a351-0b1a4482f239)



# Do you support Chrome Extensions?
The Dataverse Browser relies on the CefSharp component, which, while excellent, does not support Chrome extensions. Implementing full support would entail a considerable amount of work. While there may be potential for the Dataverse Browser to support some basic extensions in the future, it will not be able to accommodate all extensions.
