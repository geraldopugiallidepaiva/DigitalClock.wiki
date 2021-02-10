# Software requirements
This project is originally developed using [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html) for code initialization and [System Workbench for STM32](https://www.st.com/en/development-tools/sw4stm32.html) for coding, which offer free licenses for all STM32 microcontrollers and are fully compatible with Windows, Mac and Linux.

In order to use the libraries and examples provided in this page, it is necessary to have both softwares fully installed in your computer. For further information about each software, refer to the [STM32CubeMX documentation page](https://www.st.com/en/development-tools/stm32cubemx.html#documentation) and [System Workbench for STM32 documentation page](https://www.st.com/en/development-tools/sw4stm32.html#documentation).

# Dependencies
Thle Digital Clock library uses the [4ilo/HD44780-Stm32HAL](https://github.com/4ilo/HD44780-Stm32HAL/tree/master/lcd_lib) LCD libraries lcd.c and lcd.h  properly revised to fit the application, which are already included in the library files. It also uses [LCDKPD4NUCLEO_F401](https://gitlab.com/joaomorenorf/lcdkpd4nucleo_f401) keypad libraries lcdkpd4stm32f401.c and lcdkpd4stm32f401.h properly modified to fit the application, which are also already included in the library files.
Furthermore, ST HAL library is necessary for GPIO, ADC and RTC initialization, and the correct pin and peripheral initialization using the STM32CubeMX software and also must be properly added and configured for use in System Workbench for STM32. The procedures are described below for the NUCLEO-F103RB Board and the LCD Shield, but apply to any NUCLEO Board. When necessary, the steps must be altered for the specific devices used.

# Configuration procedures
## STM32CubeMX
After opening the STMCubeMX software, click on the <code>ACCESS TO BOARD SELECTOR</code> button, as shown below.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/001.png" width=100%>
</p>

Type the <code>NUCLEO-F103RB</code> board name in the upper left corner part number. The corresponding board will appear on the lower right corner.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/002.png" width=100%>
</p>

Click on the <code>Start Project</code> button in the upper right corner, as shown below.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/003.png" width=100%>
</p>

A pop-up will appear asking for the default peripheral initialization for the selected board. Click <code>Yes</code> to automatically perform clock, debug interface and on-board GPIO configuration for the NUCLEO-F103RB.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/004.png" width=35%>
</p>

A new screen will open with the microcontroller dysplayed on the right and a menu on the left. The first step will be the pin functionality selection. As an example, we will configure PA0 as an analog input pin. First, click on the pin displayed on the microcontroller image.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/005.png" width=100%>
</p>

A pop-up menu will appear with the possible attributions to the selected pin. Select <code>AD1_IN0</code>, which corresponds to connect the pin to an Analog to Digital Converter input, more specifically, the input 0 from the ADC1 peripheral.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/006.png" width=100%>
</p>

Repeat the process for the following pins and corresponding attributions:

| Pin| Attributions|
| :---: | :---: |
| `PA8` | `GPIO_Output` |
| `PA9` | `GPIO_Output` |
| `PB4` | `GPIO_Output` |
| `PB5` | `GPIO_Output` |
| `PB6` | `GPIO_Output` |
| `PB10` | `GPIO_Output` |
| `PC7` | `GPIO_Output` |

Click on <code>Timers</code> &#8594; <code>RTC</code> and make the same configuration as shown.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/012.png" width=100%>
</p>

Enable the RTC alarm interrupt through EXTI line 17.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/021.PNG" width=100%>
</p>

Then, click on the upper tab named <code>Clock Configuration</code> and check the highlighted fields to correspond the selections and values.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/007.png" width=100%>
</p>

Click on <code>Project Manager</code> and insert the name of the project in the first field, select the destination folder for the project in the second field and select the Toolchain IDE as <code>SW4STM32</code>.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/008.png" width=100%>
</p>

Click on <code>Code Generator</code> and make sure the select items correspond to the image below.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/009.png" width=100%>
</p>

Click on <code>GENERATE CODE</code>.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/010.png" width=100%>
</p>

Click on <code>Open Project</code> and the System Workbench for STM32 software will open and import the corresponding project from STM32CubeMX.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/011.png" width=45%>
</p>

## System Workbench for STM32
Download the library files from the [link](https://github.com/geraldopugiallidepaiva/DigitalClock/archive/main.zip) and extract the <code>library</code> folder.

In the <code>example</code> project, click on <code>File</code> &#8594; <code>Import</code>

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/013.png" width=100%>
</p>

Go to <code>General</code> &#8594; <code>File System</code> and click Next.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/014.png" width=100%>
</p>

Browse for the <code>library</code> folder previously downloaded and make sure to select all the files inside, which are mandatory for the library to be properly used. Select the current project folder. Under the "Advanced" section, check the items accordingly.

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/015.png" width=100%>
</p>

In the <code>example</code> project, click on <code>File</code> &#8594; <code>Properties</code>

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/016.png" width=100%>
</p>

Go to <code>C/C++ Build</code> &#8594; <code>Settings<code> &#8594; <code>MCU GCC Compiler<code> &#8594; <code>Includes<code>. Under the Include paths, click on the first icon on the left

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/017.png" width=100%>
</p>

Insert the <code>library</code> folder location, based on the workspace location (in the example, the library folder was copied inside the project location)

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/018.png" width=50%>
</p>

Go to <code>C/C++ General</code> &#8594; <code>Paths and Symbols<code>. Under the Source Location, click on the <code>Add Folder</code> button

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/019.png" width=100%>
</p>

Add the <code>library</code> folder

<p align="center">
<img src="https://github.com/geraldopugiallidepaiva/DigitalClock/blob/main/images/Getting%20started/020.png" width=70%>
</p>

# Library usage

Open the <code>main.c</code> file and include the following line in the <code>Include Section</code>

```c
/* USER CODE BEGIN Includes */
#include "RTC_DigitalClock.h"
/* USER CODE END Includes */
```

Include the following lines in the <code>Infinite Loop Section</code>

```c
/* USER CODE BEGIN WHILE */
	RTC_DC_Init();
	while (1) {
		RTC_DC_Display();
		/* USER CODE END WHILE */
```

[Back to the Home Page](https://github.com/geraldopugiallidepaiva/DigitalClock)