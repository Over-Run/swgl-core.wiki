# Getting Started

In this chapter, we'll create a colorful triangle.

This below is the finally result:  
![hello-triangle-final](https://user-images.githubusercontent.com/60126026/153740732-905a08b7-8760-49d9-b828-645f2a88269b.png)

## A Basic Application

Before we see the triangle, we must check OpenGL.

First, we'll create a Gradle project, then add dependencies.

```groovy
dependencies {
    implementation "io.github.over-run:swgl-core:${current_version}"
}
```

Replace `${current_version}` with the current version of swgl-core, and then reload the project.

When it done, copy the code and replace something.

```java
package org.overrun.swgl.test;

import org.lwjgl.glfw.GLFW;
import org.lwjgl.glfw.GLFWErrorCallback;
import org.overrun.swgl.core.GlfwApplication;
import org.overrun.swgl.core.cfg.GlobalConfig;
import org.overrun.swgl.core.cfg.WindowConfig;

import static org.overrun.swgl.core.gl.GLClear.*;

/**
 * This is our first application with a red window.
 *
 * @author Your awesome name
 */
public class HelloTriangleApp extends GlfwApplication {
    public static void main(String[] args) {
        // Launch
        new HelloTriangleApp().launch();
    }

    /**
     * Preparing application
     */
    @Override
    public void prepare() {
        // The window title
        WindowConfig.initialTitle = "Hello Triangle Application";
        // Disable v-sync
        WindowConfig.initialSwapInterval = 0;
    }

    /**
     * This method will be called after initializing OpenGL.
     */
    @Override
    public void start() {
        // Set clear color "background color" to red
        clearColor(1.0f, 0.0f, 0.0f, 1.0f);
    }

    /**
     * Calling per frames
     */
    @Override
    public void run() {
        // Clear the color and depth buffer
        clear(COLOR_BUFFER_BIT | DEPTH_BUFFER_BIT);
    }
}
```

Run. You'll get a red window. If you got an error, check if there's any problem or [post an issue](https://github.com/Over-Run/swgl-core/issues/new).

## Create a Colorful Triangle

For the example code, you can read [HelloTriangleApp.java](https://github.com/Over-Run/swgl-core/blob/0.x/src/test/java/org/overrun/swgl/test/HelloTriangleApp.java).

</details>