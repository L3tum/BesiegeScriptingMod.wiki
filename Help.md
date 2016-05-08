# Help Message with Instructions on how to use the Mod
***

## **How to write a Script and execute it**

- **1.** Select an _IDE_ (you can hover your mouse over any button to see a more detailed description).

- **2.** Press _Add References_ and input a name for your script. This is important during compilation. Additionally, you can already input more references, which your script will be using.

- **3.** Press _Add References_ again to get back to the source code editor. Now you can write your script. **DO NOT SWITCH YOUR IDE AFTER WRITING YOUR SOURCE CODE. It would be overridden.** When you're done, proceed with **_Point 4_**.

- **4.** Press _GameObject Options_. A submenu should show up with _Choose GameObject(s)_, _Show Selected_ and _Add Default_.

  - **4.1.** _Choose GameObject(s)_ Let's you select the GameObjects your Script should be attached to when you execute it. If you press it, the editor window should be invisible and a help message with further instructions should pop up in the top-left corner.

  - **4.2.** _Show Selected_ Let's you see the selected GameObject(s). You can click on one to remove it.

  - **4.3.** _Add Default_ Adds the Default GameObject to the List of selected GameObjects. It is the GameObject, which the ScriptingMod is attached to and is named _MortimersScriptingMod_
  
- **5.** _Execute_ compiles the script and attaches it to the selected GameObject(s).

  - **5.1.** **Special cases** for the IDEs Brain****, Ook and UnityScript. In order for them to work, you have to press _Convert_ first. This converts your source code into C# Source Code. This happens in order for you to be able to fix any issues that came up with the convertion.

- **6.** _Stop Script_ displays a List of currently running Scripts. Press the left MouseButton while hovering over one to destroy it. **_OnDestroy_** will be called.

- **7.** _Load_ displays a List of saved Scripts. Scripts are saved when you _execute_ them, in order to reduce data garbage on your harddrive with non-working prototypes of your Script. Click on one and the Script will be loaded into the Source Code Editor.

- **8.** _Display C# Source_ will let you switch between your original Source Code and the converted one. Only available for Brain****, Ook and UnityScript.

_Additionally, if you want to resize the window, you can enter ScaleX [value] or ScaleY [value] into the console_