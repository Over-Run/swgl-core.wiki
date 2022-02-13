# Getting Started

The part 'Getting Started' will tell you how to use the swgl.

## Chapter 1: Hello Triangle

<details>
<summary>Read this chapter</summary>

In this chapter, we will create a colorful triangle. We'll also rotate this triangle per frames.

If you done, you will see the following image:  
![hello-triangle-final](https://user-images.githubusercontent.com/60126026/153740732-905a08b7-8760-49d9-b828-645f2a88269b.png)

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

    /**
     * This method will be called after initializing OpenGL.
     */
    @Override
    public void start() {
        // Set the clear to red
        clearColor(1.0f, 0.0f, 0.0f, 1.0f);
    }

    /**
     * This method will be called per frame.
     */
    @Override
    public void run() {
        // Clear the color and depth
        clear(COLOR_BUFFER_BIT | DEPTH_BUFFER_BIT);
    }

    /**
     * This method will be called after closing.
     */
    @Override
    public void postClose() {
        // Free the error callback
        Objects.requireNonNull(GLFW.glfwSetErrorCallback(null)).free();
    }
}
```
And then run this code. You should see a window cleared by red color.

You just need to read the comment in the code and understand.

### Create a colorful triangle

First, we list a creation order.

1. Setup the GLProgram
2. Setup the shaders
3. Setup the mesh

By this way, we can bind the program, render the mesh and unbind the program to render our triangle.

Let's code.

The Step 1 is setup the GLProgram.  
The GLProgram is the base of the application. You can't render anything without a program. So, we'll create a program by this code:
```java
program = new GLProgram.Default(
    new VertexLayout(VertexFormat.POSITION_FMT, VertexFormat.COLOR_FMT) {
        @Override
        public void beginDraw() {
            VertexFormat.POSITION_FMT.beginDraw(program, "Position");
            VertexFormat.COLOR_FMT.beginDraw(program, "Color");
        }

        @Override
        public void endDraw() {
            VertexFormat.POSITION_FMT.endDraw(program, "Position");
            VertexFormat.COLOR_FMT.endDraw(program, "Color");
        }

        @Override
        public boolean hasPosition() {
            return true;
        }

        @Override
        public boolean hasColor() {
            return true;
        }

        @Override
        public boolean hasTexture(int unit) {
            return false;
        }

        @Override
        public boolean hasNormal() {
            return false;
        }
    });
program.create();
```
Maybe it's too long for you, but it doesn't matter.

***

The Step 2 is setup the shaders.

To setup the shader, you need to get a **FileSystem**. Use the `DefaultFileSystems` to do that.  
The next, we use `PlainTextAsset.createStr` to get the shader's content and use.  
At the last, we use `Shaders.linkSimple` to compile the shaders and link the program.  
You should get the code like this below:
```java
var fs = DefaultFileSystems.of(HelloTriangleApp.class);
var result = Shaders.linkSimple(program,
    PlainTextAsset.createStr(fs, "shaders/hellotriangle/shader.vert"),
    PlainTextAsset.createStr(fs, "shaders/hellotriangle/shader.frag"));
```

<details>
<summary>Additional: The shader sources</summary>

the vertex shader:  
```c
// For compatible, we use GLSL 1.1
#version 110

attribute vec3 Position;
attribute vec4 Color;

varying vec4 vertexColor;

uniform mat4 ModelViewMat;

void main() {
    gl_Position = ModelViewMat * vec4(Position, 1.0);
    vertexColor = Color;
}
```

the fragment shader:  
```c
#version 110

varying vec4 vertexColor;

void main() {
    gl_FragColor = vertexColor;
}
```
</details>

***

The Step 3 is setup the mesh.

For the example code, you can read [HelloTriangleApp.java](/src/test/java/org/overrun/swgl/test/HelloTriangleApp.java).

</details>