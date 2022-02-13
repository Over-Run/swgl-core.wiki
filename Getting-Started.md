# Getting Started

The part 'Getting Started' will tell you how to use the swgl.

## Chapter 1: Hello Triangle

In this chapter, we will create a colorful triangle. We'll also rotate this triangle by time.

### A Basic LWJGL Application

Before creating the triangle, we need to create a basic LWJGL application to check if your computer can run OpenGL apps.

First, we create a Gradle Project. Just by your IDE.  
Next, add the dependency to the Gradle Build Script `build.gradle`:
```groovy
dependencies {
    implementation "io.github.over-run:swgl-core:${current_version}"
}
```
You should replace the `${current_version}` part with the swgl's current version.

After you see `BUILD SUCCESSFUL`, you can copy down this code:
```java
package org.overrun.swgl.test;

import org.lwjgl.glfw.GLFW;
import org.lwjgl.glfw.GLFWErrorCallback;
import org.overrun.swgl.core.GlfwApplication;
import org.overrun.swgl.core.cfg.GlobalConfig;

import java.util.Objects;

import static org.overrun.swgl.core.gl.GLClear.*;

/**
 * This is our application.<br>
 * It contains a window cleared by red screen.
 *
 * @author You name
 */
public class HelloTriangleApp extends GlfwApplication {
    public static void main(String[] args) {
        // Construct and boot our application.
        var app = new HelloTriangleApp();
        // All applications must invoke the method `boot` to start.
        app.boot();
    }

    /**
     * This method will be called on calling `boot`.
     */
    @Override
    public void preStart() {
        // Setup an error callback. The default implementation
        // will print the error message in System.err.
        GLFWErrorCallback.createPrint(System.err).set();
        // Set the title. You can modify it.
        GlobalConfig.initialTitle = "Hello Triangle Application";
        // Set the swap interval. Try to change it to 1 to enable the v-sync.
        // The final swap interval is: flushFrequecy * initialSwapInterval
        GlobalConfig.initialSwapInterval = 0;
    }

    @Override
    public void start() {
        clearColor(1.0f, 0.0f, 0.0f, 1.0f);
    }

    @Override
    public void run() {
        clear(COLOR_BUFFER_BIT | DEPTH_BUFFER_BIT);
    }

    @Override
    public void postClose() {
        Objects.requireNonNull(GLFW.glfwSetErrorCallback(null)).free();
    }
}
```
And then run this code. You should see a window cleared by red color.

You just need to read the comment in the code and understand.
