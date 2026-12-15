# Arduino 教程

## 1. 资料下载  

下载好对应的Arduino资料（包含示例代码和库文件），才能进行后面的实验操作。

[Arduino资料](./Arduino资料.7z)

## 2. Arduino IDE 开发环境设置

### 2.1 Windows 系统

**特别提醒：本教程采用的 Arduino IDE 版本是 2.3.10 。如果是其他版本的话，不能保证本教程提供的示例代码能编译和上传成功。** 

#### 2.1.1 Arduino IDE下载 

我们先到Arduino官方的网站：[Software | Arduino](https://www.arduino.cc/en/software/) 下载 Arduino IDE。

Arduino 软件有很多版本，有Windows，Mac，Linux系统的（如下图），而且还有过去老的版本，你只需要下载一个适合自己计算机系统的版本即可。

这里是以下载 **Windows Win 10 or newer(64-bit)** 为例，你也可以根据自己所需，选择下载 **Windows ZIP file**。选择如下图。

![a2](./media/Arduino_2.3.6-a2.png)

这里我们以Windows系统的为例给大家介绍下载和安装的步骤。Windows系统的也有两个版本，一个版本是安装版：Windows Win 10 or newer(64-bit) ；另一个是下载版：Windows ZIP file，是不用安装，直接下载文件到电脑，解压缩就可以用了。

#### 2.1.2 Arduino IDE安装

1\. 保存从软件页面下载的.exe文件到硬盘驱动器，然后简单地运行该文件.

![a5](./media/Arduino_2.3.6-a5.png)

2\. 阅读许可协议并同意.

![a6](./media/Arduino_2.3.6-a6.png)

3\. 选择安装选项.

![a7](./media/Arduino_2.3.6-a7.png)

4\. 选择安装位置.

![a8](./media/Arduino_2.3.6-a8.png)

5\. 单击 "完成" 并运行Arduino IDE

![a9](./media/Arduino_2.3.6-a9.png)

### 2.2 MacOS 系统

#### 2.2.1 Arduino IDE下载

我们先到Arduino官方的网站：[Software | Arduino](https://www.arduino.cc/en/software/) 下载 Arduino IDE。

不同的系统，需要下载不同的Arduino IDE，下载方式和 Windows 类似。这里是以下载 **macOS Intel 10.15 Catalina or newer(64-bit)** 为例，你也可以根据自己所需，选择下载 **macOS Apple Silicon 11 Big Sur or newer(64-bit)**。选择如下图。

![](./media/Arduino_2.3.6-a4.png)

#### 2.2.2 Arduino IDE安装

Arduino IDE下载之后，双击下载的`arduino_ide_xxxx.dmg`文件并按照说明将 **Arduino IDE.app** 复制粘贴到 **Applications** 文件夹，几秒钟后您将看到 Arduino IDE 安装成功.

![media](./media/Arduino_2.3.6-Mac.png)

### 2.3 Linux 系统

#### 2.3.1 Arduino IDE下载

我们先到Arduino官方的网站：[Software | Arduino](https://www.arduino.cc/en/software/) 下载 Arduino IDE。

不同的系统，需要下载不同的Arduino IDE，下载方式和Windows类似。这里是以下载 **Linux Applmage(64-bit X86-64)** 为例，你也可以根据自己所需，选择下载 **Linux ZIP file(64-bit X86-64)**。选择如下图。

![media](./media/a4-1.png)

#### 2.3.2 Arduino IDE安装

关于在 Linux 系统上安装 Arduino IDE 2 的教程，请参考链接：[https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/#linux](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/#linux)

### 2.4 设置Arduino IDE语言

⚠️ **特别提醒：Windows系统、MAC系统等不同系统，Arduino IDE语言设置方法差不多，可以参考。**

1\. 首先打开Arduino IDE.

![media](./media/Arduino_2.3.6-ArduinoIDE.png)

2\. 点击 “**File** ——>**Preferences...**”，在 **Preferences** 对话框中，单击 “**English**” 按钮选择 “**中文(简体)**”，然后单击 “**OK**”.

![media](./media/Arduino_2.3.6-a0.png)

![media](./media/Arduino_2.3.6-a29-1.png)

3\. 这样，Arduino IDE的语言切换完成了，Arduino IDE的语言为中文(简体)。

![media](./media/Arduino_2.3.6-a29-2.png)

### 2.5 Arduino IDE说明

![](./media/Arduino_2.3.6-a35.png)

1\. “文件”：列表里面的功能有新建项目，打开程序，打开最近使用的代码，打开示例代码，关闭IDE，保存代码，首选项，高级设置等。

2\. “编辑”：列表里面的功能有复制，粘贴，自动格式化，字体大小等这个一般都是使用快捷键进行操作。（建议坚持使用快捷键，接触多了就水到渠成了）。

3\. “项目”：列明里面的常用功能有验证\编译代码，上传代码，导入库等。

4\. “工具”：列表里面的常用功能有开发板选择，端口选择，这两个很重要。

5\. “帮助”：点击这个可以查看IDE版本已经官方的参考文件。

6\. “串口绘图仪”：它会将串口的数据以折线图的样式显示出来。

7\. “串口监视器”：可以将我们需要查看的数据在这里进行打印显示。

8\. 验证程序按钮。

9\. 验证并上传程序按钮。

10\. “项目文件夹”：可以新建项目，还可以只有arduino Cloud进行同步和编辑。

11\. “开发板管理器”：可以添加或删除开发板。

12\. “库管理”：就要添加和删除库。

13\. “调试”：可以对代码进行监视与断点调试。

14\. 搜索框。

15\. 代码编辑区。

16\. IDE提示区（上传代码报错或成功）和串口监视器显示区

至此Arduino IDE说明教程结束了，请学习如何给Arduino IDE添加库文件，如果没有添加库文件IDE会报错。

### 2.6 导入库文件 

在这里，我们将为您介绍最简单的添加库的方法。我们是以添加 paj7620 库文件为例。

1\. 首先，打开Arduino IDE.

![Img](./media/Arduino_2.3.6-a30-1.png)

2\. 然后，依次点击IDE左上角的 “**项目” > “导入库” > “添加 .Zip 库...”**

![a45](./media/Arduino_2.3.6-a45.png)

3\. 导航到库文件所在的目录（在 `资料下载` 中下载的ZIP文件解压，这里是以资料下载到电脑桌面上为例），打开文件夹 `Arduino_库文件`，然后选择`Gesture_PAJ7620.zip`文件，点击 “**打开**” 按钮。

![a46](./media/QQ03.png)

4\. 安装完成后，你将收到一条通知（已从Gesture_PAJ7620.zip存档成功安装库），同时输出框会显示 “**Library installed**”，确认该库已成功添加到Arduino IDE中。下次需要使用此库时，你不需要重复安装过程。

![a47](./media/Arduino_2.3.6-a47.png)


## 3. 接线图  

![](./media/0c5736f2d990a7dbc32ea958f3b66e23.png) 

## 4. 测试代码 

```cpp  
/*  
 * 名称   : PAJ7620U2 gesture recognition
 * 功能   : 读取PAJ7620U2手势识别传感器传感器检测手势方向
 * 作者   : http://www.keyes-robot.com/ 
*/
#include <Wire.h>
#include "paj7620.h"
/* 
注意: 当你想识别前向/后向手势时，手势的反应时间必须小于GES_ENTRY_TIME(0.8s). 
        您也可以根据实际情况调整反应时间.
*/
#define GES_REACTION_TIME  500       // 您可以根据实际情况调整反应时间
#define GES_ENTRY_TIME    800       // 当你想识别前向/后向手势时，手势的反应时间必须小于GES_ENTRY_TIME(0.8s). 
#define GES_QUIT_TIME    1000

void setup(){
  uint8_t error = 0;
  Serial.begin(9600);
  Serial.println("\nPAJ7620U2 TEST DEMO: Recognize 9 gestures.");

  error = paj7620Init();      // 初始化Paj7620寄存器
  if (error) {
    Serial.print("INIT ERROR,CODE:");
    Serial.println(error);
  }
  else{
    Serial.println("INIT OK");
  }
  Serial.println("Please input your gestures:\n");
}

void loop(){
  uint8_t data = 0, data1 = 0, error;
  error = paj7620ReadReg(0x43, 1, &data);       // 读取 Reg_0x43/0x44 的手势结果.
  if (!error) {
    switch (data) {                  // 当检测到不同的手势时，变量`data`将被paj7620ReadReg设置为不同的值(0x43, 1, &data).
      case GES_RIGHT_FLAG:
        delay(GES_ENTRY_TIME);
        paj7620ReadReg(0x43, 1, &data);
        if(data == GES_FORWARD_FLAG) {
          Serial.println("Forward");
          delay(GES_QUIT_TIME);
        }
        else if(data == GES_BACKWARD_FLAG) {
          Serial.println("Backward");
          delay(GES_QUIT_TIME);
        }
        else{
          Serial.println("Right");
        }          
        break;
      case GES_LEFT_FLAG: 
        delay(GES_ENTRY_TIME);
        paj7620ReadReg(0x43, 1, &data);
        if(data == GES_FORWARD_FLAG) {
          Serial.println("Forward");
          delay(GES_QUIT_TIME);
        }
        else if(data == GES_BACKWARD_FLAG) {
          Serial.println("Backward");
          delay(GES_QUIT_TIME);
        }
        else{
          Serial.println("Left");
        }          
        break;
      case GES_UP_FLAG:
        delay(GES_ENTRY_TIME);
        paj7620ReadReg(0x43, 1, &data);
        if(data == GES_FORWARD_FLAG) {
          Serial.println("Forward");
          delay(GES_QUIT_TIME);
        }
        else if(data == GES_BACKWARD_FLAG) {
          Serial.println("Backward");
          delay(GES_QUIT_TIME);
        }
        else{
          Serial.println("Up");
        }          
        break;
      case GES_DOWN_FLAG:
        delay(GES_ENTRY_TIME);
        paj7620ReadReg(0x43, 1, &data);
        if(data == GES_FORWARD_FLAG) {
          Serial.println("Forward");
          delay(GES_QUIT_TIME);
        }
        else if(data == GES_BACKWARD_FLAG) {
          Serial.println("Backward");
          delay(GES_QUIT_TIME);
        }
        else{
          Serial.println("Down");
        }          
        break;
      case GES_FORWARD_FLAG:
        Serial.println("Forward");
        delay(GES_QUIT_TIME);
        break;
      case GES_BACKWARD_FLAG:     
        Serial.println("Backward");
        delay(GES_QUIT_TIME);
        break;
      case GES_CLOCKWISE_FLAG:
        Serial.println("Clockwise");
        break;
      case GES_COUNT_CLOCKWISE_FLAG:
        Serial.println("anti-clockwise");
        break;  
      default:
        paj7620ReadReg(0x44, 1, &data1);
        if (data1 == GES_WAVE_FLAG) 
        {
          Serial.println("wave");
        }
        break;
    }
  }
  delay(50);
}  
```

## 5. 代码说明  

这段代码通过 **Paj7620** 传感器识别手势并输出相应的指令。这个传感器能够识别多种手势，包括上下左右、前进、后退等。

### 代码结构

1. **头文件引入**

```cpp
#include <Wire.h>  
#include "paj7620.h"  
```
- `Wire.h`: 这个库用于通过 I2C 总线与设备通信。
- `paj7620.h`: 这是 Paj7620 传感器的库，包含与该传感器的交互函数。

2. **常量定义**

```cpp
#define GES_REACTION_TIME 500 // 可调整反应时间，根据实际情况设置。  
#define GES_ENTRY_TIME 800 // 回应前进/后退手势的时间限制（0.8秒)。  
#define GES_QUIT_TIME 1000 // 退出的时间（1秒）。  
```
- `GES_REACTION_TIME`: 手势识别的反应时间，可以根据需要调整。
- `GES_ENTRY_TIME`: 调整的时间限制，确保手势在此时间内得到响应。
- `GES_QUIT_TIME`: 识别后所需等待的时间。

3. **初始化设置**

```cpp
void setup(){
  uint8_t error = 0;
  Serial.begin(9600);
  Serial.println("\nPAJ7620U2 TEST DEMO: Recognize 9 gestures.");

  error = paj7620Init();      // 初始化Paj7620寄存器
  if (error) {
    Serial.print("INIT ERROR,CODE:");
    Serial.println(error);
  }
  else{
    Serial.println("INIT OK");
  }
  Serial.println("Please input your gestures:\n");
} 
```
- `setup()`函数用于初始化代码运行时的设置。
- 开启串口通信并设置波特率为9600。
- 调用 `paj7620Init()` 函数来初始化传感器的寄存器。如果返回错误，则输出错误编码；否则，输出初始化成功的信息。

4. **主循环**

```cpp
void loop()  {  
   uint8_t data = 0, data1 = 0, error;  
   error = paj7620ReadReg(0x43, 1, &data); // 从 Bank_0_Reg_0x43/0x44 读取手势结果。  
   if (!error)  
   {  
      switch (data)   
      {  
          // 各种手势处理...
      }  
   }  
   delay(100);  // 等待 100 毫秒  
}  
```
- `loop()`函数是程序的主循环，会不断执行。
- 读取传感器的手势数据（寄存器 `0x43`）并存储在变量 `data` 中。
- 如果读取成功，不同的 `case` 会根据返回的手势数据执行相应的动作。

### 手势识别和输出

在主循环中，通过 `switch` 语句处理不同的手势识别。下面是一些手势及其相应的逻辑：

- **右手势**
```cpp
case GES_RIGHT_FLAG:
delay(GES_ENTRY_TIME);
paj7620ReadReg(0x43, 1, &data);
if(data == GES_FORWARD_FLAG) {
    Serial.println("Forward");
    delay(GES_QUIT_TIME);
}
else if(data == GES_BACKWARD_FLAG) {
    Serial.println("Backward");
    delay(GES_QUIT_TIME);
}
else{
    Serial.println("Right");
}          
break; 
```
- 当检测到右手势后，程序会等待 `GES_ENTRY_TIME` 毫秒，之后再次读取手势数据。
- 如果是“前进”或“后退”的手势，则分别输出相应的信息，并在输出后再等待 `GES_QUIT_TIME` 毫秒。
- 如果检测到的手势不是“前进”或“后退”，则输出“右”。

- **其他手势**
  - 各个手势（左、上、下、前进、后退、顺时针、逆时针）使用类似的逻辑进行处理。
  
- **挥手手势**
```cpp
default:
paj7620ReadReg(0x44, 1, &data1);
if (data1 == GES_WAVE_FLAG) 
{
    Serial.println("wave");
}
break;  
```
- 如果未检测到特定手势，程序会检查是否为挥手手势，并输出相关信息。

## 6. 测试结果  

按照接线图连接模块，选择好正确的开发板板型与串口端口，并烧录程序，上电后，打开串口监视器并设置波特率为9600，当在模块前方展示手势时，串口监视器将实时显示对应的手势识别结果，如“Forward”、“Backward”等。

![a47](./media/QQ04.png)

![a47](./media/QQ05.png)

![a47](./media/QQ06.png)

![a47](./media/933eb50102612b6991c2edd209f9635d.png)
