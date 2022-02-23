# Getting Started

此部分教你如何使用 swgl。

## 第 1 章: Hello Triangle

<details>
<summary>阅读本章</summary>

在本章，我们将创建一个随着时间旋转的鲜艳的三角形。

以下是最终效果图:  
![hello-triangle-final](https://user-images.githubusercontent.com/60126026/153740732-905a08b7-8760-49d9-b828-645f2a88269b.png)

### 一个基本的 LWJGL 应用

在创建三角形之前，我们需要测试一下电脑是否能够运行 OpenGL。不要略过此部分。

首先，我们将在 IDE 中创建一个 Gradle 项目，然后在`build.gradle`中添加依赖:
```groovy
dependencies {
    implementation "io.github.over-run:swgl-core:${current_version}"
}
```
将`${current_version}`改为 swgl-core 的当前版本。然后刷新项目。

在你看到`BUILD SUCCESSFUL`后，复制以下代码。
```java
package org.overrun.swgl.test;

import org.lwjgl.glfw.GLFW;
import org.lwjgl.glfw.GLFWErrorCallback;
import org.overrun.swgl.core.GlfwApplication;
import org.overrun.swgl.core.cfg.GlobalConfig;

import java.util.Objects;

import static org.overrun.swgl.core.gl.GLClear.*;

/**
 * 这是我们首个应用程序。<br>
 * 它包含一个红色的窗口。
 *
 * @author 改成你的名字，记录下我们的成就！
 */
public class HelloTriangleApp extends GlfwApplication {
    public static void main(String[] args) {
        // 构造方法
        var app = new HelloTriangleApp();
        // 所有应用程序都必须调用方法`boot`以启动。
        app.boot();
    }

    /**
     * This method will be called on calling `boot`.
     */
    @Override
    public void preStart() {
        // 设置一个错误回答。默认实现将错误信息输出到 System.err。
        GLFWErrorCallback.createPrint(System.err).set();
        // 试着修改标题！
        GlobalConfig.initialTitle = "Hello Triangle Application";
        // 设置交换间隔。
        // GLFW 使用了双缓冲技术，其中一个缓冲是我们的“画布”，另一个就是用户看到的内容。
        // 将“画布”上的“画”贴给用户看，这就是“交换”。
        // 交换间隔指示 GLFW 应隔多久交换一次缓冲区。计算方法就是交换间隔乘显示器刷新频率。
        // 设置到 1 以启动垂直同步。
        GlobalConfig.initialSwapInterval = 0;
    }

    /**
     * This method will be called after initializing OpenGL.
     */
    @Override
    public void start() {
        // 设为红色
        clearColor(1.0f, 0.0f, 0.0f, 1.0f);
    }

    /**
     * 每帧调用。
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
        // 释放错误回调
        Objects.requireNonNull(GLFW.glfwSetErrorCallback(null)).free();
    }
}
```
运行此代码。你应该得到一个红色的窗口。

### 创建一个鲜艳的三角形

**以下内容尚未重写**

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