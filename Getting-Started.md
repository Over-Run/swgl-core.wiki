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

To create a triangle, we need a program, a vao and a vbo.

First, we define a class member:

```java
import org.overrun.swgl.core.gl.GLProgram;

private GLProgram program;
```

And then we create a `ResManager`. A resource manager can auto-cleanup the resource.

Create the program with `resManager` in `start()`:

```java
// Create a resource manager
resManager = new ResManager();
// Create a program. It will be auto-deleted.
program = resManager.addResource(new GLProgram());
```

Now we can create shaders and link the program:
```java
// Create shaders and link the program
GLShaders.linkSimple(program,
    """
        #version 330 core
        layout (location = 0) in vec2 Position;
        void main() {
            gl_Position = vec4(Position, 0.0, 1.0);
        }""",
    """
        #version 330 core
        out vec4 FragColor;
        void main() {
            FragColor = vec4(1.0);
        }""");
```

---

Next we create vao and vbo.

Define class member:

```java
private GLVao vao;
private IGLBuffer.Single vbo;
```

Note that there are 2 implementations of `IGLBuffer` and we use `Single`. `Array` contains `Single`s.

Now create them. This is easy:

```java
```

---

For the example code, you can read [HelloTriangleApp.java](https://github.com/Over-Run/swgl-core/blob/0.x/src/test/java/org/overrun/swgl/test/HelloTriangleApp.java).
