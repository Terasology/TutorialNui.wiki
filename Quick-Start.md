# NUI Quick Start

As an introduction to the framework, let's create a simple user interface (also referred to as a _screen_ or _screen layer_) that will interact with Terasology's in-game systems to display an overview of your game environment.

## 1. Set up the module and screen

To get started, [create a new module](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules#create-a-new-module) called TutorialNui (or any other name of your choosing).

In the new module, navigate to the `assets/ui` folder and create a new file called `environmentInfoScreen.ui`. In Terasology, `.ui` files are JSON-based hierarchical structures that contain information about the layout and structure of the user interface separated from the application logic, and can be created/edited using the in-game NUI editor - they are fairly similar in concept to markup files such as FXML (JavaFX) or Qt UI (Qt).

Add the following starter code to the file:

```json
{
    "type": "EnvironmentInfoScreen",
    "contents": {
        "type": "UILabel",
        "text": "Environment Info"
    }
}
```

- The root element of a `.ui` file is always a JSON object representing a `CoreScreenLayer` override. It contains a reference to the type of the screen, its' base widget and some optional parameters such as the skin type.
- The second line sets the type of the screen to `EnvironmentInfoScreen`. When the screen is loaded, the NUI manager will attempt to find a `CoreScreenLayer` override with the specified name in the currently loaded modules - if it exists, the screen will be initialised according to its' methods. Note that the type of the screen does not have to have the same name as the asset file, though it's a commonly followed and recommended convention.
- The third line sets the "contents" property of the screen specifying a single base _widget_, or UI element. Generally this would be a _layout_ - a widget containing one or more widgets that are structured according to the type of the layout. However, a is a perfectly valid option.
- The fourth line specifies the "contents" widgets as having the "UILabel" type, whereas the fifth sets it "text" property (a String) to "Environment Info".

Next up, create a new Java class - `org.terasology.nui.EnvironmentInfoScreen`. This file will include the code to initialise and populate the user interface and add event handlers to the interface's control elements. For now, add the following stub to the file:

```java
package org.terasology.tutorialnui;

import org.terasology.rendering.nui.CoreScreenLayer;

public class EnvironmentInfoScreen extends CoreScreenLayer {
    @Override
    public void initialise() {
    }
}
```

## 2. Display the screen

Create a new game with the custom module enabled. Once in-game, open the console and type `showScreen environmentInfoScreen`, then close the console. If the module has been set up correctly, you'll see a new element added to the in-game interface:

![Quick Start Screen 1](Quick-Start-Screen-01.png)

To close the screen, press ESC.

## 3. Setup the layout

Let's expand the to a full-fledged layout with three elements:
- A label containing a title for the screen.
- A text area that will contain information about the environment.
- A button that will populate (or update) the text area when clicked.

First of all, replace the `UILabel` with a `relativeLayout` - as mentioned previously, a layout is a composite widget that stores an array of widgets and renders them according to information stored in the widgets' `layoutInfo` properties. 

```json
{
    "type": "EnvironmentInfoScreen",
    "contents": {
        "type": "relativeLayout",
        "contents": []
    }
}
```

The layout will contain a single widget of type `UIBox` - a simple widget container which stores another widget and renders it along with a rectangular background. Wrapping the `UIBox` in a container allows us to customize its' position and relative size within the `relativeLayout` - in particular, set a fixed width and height for the element and place it at the center of the screen. Copy the following code to the `.ui` file:

```json
{
    "type": "EnvironmentInfoScreen",
    "contents": {
        "type": "relativeLayout",
        "contents": [
            {
                "type": "UIBox",
                "layoutInfo": {
                    "width": 300,
                    "height": 300,
                    "position-horizontal-center": {},
                    "position-vertical-center": {}
                },
                "content": {}
            }
        ]
    }
}
```

Update the `UIBox` itself to contain another layout that will contain the three elements we've mentioned previously:

```json
"type": "UIBox",
"layoutInfo": {
    "width": 300,
    "height": 300,
    "position-horizontal-center": {},
    "position-vertical-center": {}
},
"content": {
    "type": "relativeLayout",
    "contents": []
}
```

Finally, place the three objects within the layout:

```json
"contents": [
    {
        "type": "UILabel",
        "id": "environmentInfoLabel",
        "text": "Environment Info",
        "layoutInfo": {
            "use-content-width": true,
            "position-horizontal-center": {},
            "height": 30
        }
    },
    {
        "type": "UIText",
        "text": "<Placeholder text>",
        "id": "infoArea",
        "layoutInfo": {
            "position-top": {
                "widget": "environmentInfoLabel",
                "target": "BOTTOM"
            },
            "position-bottom": {
                "widget": "updateInfoButton",
                "target": "TOP"
            }
        },
        "multiline": true,
        "readOnly": true
    },
    {
        "type": "UIButton",
        "id": "updateInfoButton",
        "text": "Update Information",
        "layoutInfo": {
            "use-content-height": true,
            "position-bottom": {}
        }
    }
]
```

- The `id` field denotes the identifier for a widget. It can be used in the `EnvironmentInfoScreen` class to detect a widget and modify its' various properties, as well as in the `.ui` file when a widget reference is needed.
- The `UIText` widget includes two widget-specific properties: `multiline` and `readOnly`. In a widget, every field annotated with `@LayoutConfig` can be retrieved and deserialized from a `.ui` file.
- For the `UIText` widget, we've used the relativity constraints of `relativeLayout`, placing it at the bottom of the `UILabel` but on the top of the `UIButton`.

Re-run the game and run `showScreen environmentInfoScreen` to view the final interface. (You can actually keep the game running - changes to an asset file such as `.ui` are tracked by the game and will be applied when the file is saved and the screen is restarted!)

![Quick Start Screen 2](Quick-Start-Screen-02.png)

## 4. Code the underlying class.

Let's now move to the `EnvironmentInfoScreen` class to code the functionality that will make the interface display the information about the environment when prompted.

The main function that connects the "controller" class with the underlying `.ui` file is `find(String targetId, Class<T extends UIWidget> type)` that finds an element with a given id in the widget hierarchy and returns the object it represents. Use the method to retrieve two widgets that we'll be modifying:

```java
package org.terasology.tutorialnui;

import org.terasology.rendering.nui.CoreScreenLayer;
import org.terasology.rendering.nui.widgets.UIButton;
import org.terasology.rendering.nui.widgets.UIText;

public class EnvironmentInfoScreen extends CoreScreenLayer {
    private UIText infoArea;
    private UIButton updateInfoButton;

    @Override
    public void initialise() {
        infoArea = find("infoArea", UIText.class);
        updateInfoButton = find("updateInfoButton", UIButton.class);
    }
}
```

Let's now change the code so that `updateInfoButton` changes the value of the `infoArea` when clicked. This can be done by to.

```java
package org.terasology.tutorialnui;

import org.terasology.engine.Time;
import org.terasology.registry.In;
import org.terasology.rendering.nui.CoreScreenLayer;
import org.terasology.rendering.nui.widgets.UIButton;
import org.terasology.rendering.nui.widgets.UIText;

public class EnvironmentInfoScreen extends CoreScreenLayer {
    private UIText infoArea;
    private UIButton updateInfoButton;

    @In
    private Time time;

    @Override
    public void initialise() {
        infoArea = find("infoArea", UIText.class);
        updateInfoButton = find("updateInfoButton", UIButton.class);

        if (updateInfoButton != null) {
            updateInfoButton.subscribe(button -> {
                final double bytesInMegabyte = 1048576.0;
                double memoryUsage = ((double) Runtime.getRuntime().totalMemory() - (double) Runtime.getRuntime().freeMemory()) / bytesInMegabyte;
                infoArea.setText(String.format("Welcome to the environment info screen!%n" +
                        "The current world has been active for %.0f (in-game) seconds.%n" +
                        "Currently running at %.2f FPS and using %.2f MB of memory out of %.2f available.",
                    time.getGameTime(), time.getFps(),
                    memoryUsage, Runtime.getRuntime().maxMemory() / bytesInMegabyte));
            });
        }
    }
}
```

Launch the game again and take a look at the final interactive screen. Congratulations, your first NUI-based screen is now complete!

![Quick Start Screen 3](Quick-Start-Screen-03.png)

_The full code for this tutorial can be found at [EnvironmentInfoScreen.java](https://github.com/Terasology/TutorialNui/blob/master/src/main/java/org/terasology/tutorialnui/EnvironmentInfoScreen.java) and [environmentInfoScreen.ui](https://github.com/Terasology/TutorialNui/blob/master/assets/ui/environmentInfoScreen.ui)._