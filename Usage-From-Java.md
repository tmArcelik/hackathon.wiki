#### Prerequisites
----
#####Java files

Printer service can be used via [Binder](../../sw/binder) IPC. To achive this, the following files should be added to the java project. Copies of those files can be obtained form the [example project](https://35.205.196.69/Project400TR/PrinterServiceTest).

**Aidl file:** consists definitions of functions that are available in the service.  
**PrinterDefinitions Class file:** consist a class that includes utilities and definitions for the service usage.

#####Running the Native service

Printer service shuold be up and running in the native layer in order to use any functionality described in this document. If the service is automatically started on boot in your system, you can skip this section. Otherwise, you should copy printer service files to device, and should execute the service manually each time device reboots. Here is the recommended method of doing this:

**1. Obtain files. **  
Files you need to copy is in [PrinterService project on gitlab](https://35.205.196.69/Project400TR/PrinterService) under [dist folder](https://35.205.196.69/Project400TR/PrinterService/tree/master/dist/).

Dist folder has a bash script, setUpService.sh, that applies all the following steps. Below steps are added in case something goes wrong with the script and manual setup is needed. Note that all the commands in the script are adb commands and it should work on a batch script on windows as well.

Note: setUpService.sh must be called in dist directory because it contains relative paths.

**2. Copy them to somewhere in the device**  
Assuming  destination path is '/data/local/tmp/', you can achieve this by commands like:
```bash
#remove old files if there are
adb shell rm -fr /data/local/tmp/printerService/

#create new directories
adb shell mkdir /data/local/tmp/printerService/
adb shell mkdir /data/local/tmp/printerService/fonts/
adb shell mkdir /data/local/tmp/printerService/bmpFiles/
    
#copy new content
adb push ./printerService /data/local/tmp/
```

**3. Make sure system allows applications to communicate with native programs**  
	by running `adb shell su 0 setenforce 0`

**4. Go to your program path and run the service**  
`adb shell 'cd /data/local/tmp/printerService/ && ./printerService`

<br/>
#### Definitions  
---

**Line Width:** Thermal printer has a fixed line width in pixels. It's 48x8, that is 384 pixels. It should be taken into consideration when using functions like drawLine, setCursorPosition, addTextToLine.

**Cursor Position:** Cursor position is the horizontal position where the text added by addText() function will be processed into line bitmap. It is incremented automatically.

**LineSpacing:** Vertical placement of the lines. If linespacing is 1, lines are spaced tightly, If linespacing is 1.5 there will be a half line sized gap between them etc. Line spacing cannot be less than 1.



<html><body><div class="mxgraph" style="max-width:100%;border:1px solid transparent;" data-mxgraph="{&quot;highlight&quot;:&quot;#0000ff&quot;,&quot;nav&quot;:true,&quot;resize&quot;:true,&quot;toolbar&quot;:&quot;zoom layers lightbox&quot;,&quot;edit&quot;:&quot;_blank&quot;,&quot;xml&quot;:&quot;&lt;mxfile modified=\&quot;2019-02-26T08:04:44.361Z\&quot; host=\&quot;www.draw.io\&quot; agent=\&quot;Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/72.0.3626.119 Safari/537.36\&quot; etag=\&quot;pwNrzJFLsOc27Crf5sq5\&quot; version=\&quot;10.2.8\&quot; type=\&quot;onedrive\&quot;&gt;&lt;diagram id=\&quot;lmao1QJkjydzgNSDWZ89\&quot; name=\&quot;Page-1\&quot;&gt;xVfbkqM2EP0aP9oFwjb40Zd1UpVJMlWzVck+pWSQQTWCJkKM8X59WiAZMDjemfUm9oPoo1ZLnL6JibdNq58kzZNfIWJiQpyomni7CSHunCxx0Mi5QfwVaYBY8sgotcAL/8oM6Bi05BEreooKQCie98EQsoyFqodRKeHUVzuC6O+a05gNgJeQiiH6B49U0qDBwmnxnxmPE7uz65iZlFplAxQJjeDUgbxPE28rAVTzlFZbJjR5lpdm3f7G7OVgkmXqWxYE1D+Vv0XVCZ62u5ftL0Uiv0yNM96oKM0Lm8Oqs2VAQplFTBtxJt7mlHDFXnIa6tkT+hyxRKUCJRcfjTkmFatuntO9vD2GDYOUKXlGFbPAUmsCZmkC6NSyv1wZlaTLvCWeGo/HF8stKfhgeHkHR94IR0uB226OgK/UJWv5dwl2YlrUwbxGBZ/kVTuJT7EeP7NKWUt4sMZYMzVwgtK6PaYLJeGVbUGARCSDjOl9uRBXEBU8zlAMkX6G+EY7h2OAr81EyqNIbzPq2r7zH+Ddi5vOVh76dz7iXvKjvDu/nwEsi9a6lGgWBS0KHtb8U6mG8CAXWDQoMHe56nCxGOHCYpIJqvhb3/wYQWaHZ+B1vI4nmrfsGyiglCEza7p15cqMP/93O8hTzNTATu2syzt/3H+L785OEoxlJ4401SmQHQo9PHFMJ+I0TYA486AKcHjmFRPFte7Hs1oyPBc91Ao643JNW03kYjNZ7N6Vz4IemNjQ8DWus9jWhQnxjvVP7wySf8UT0rv12/RXc7S2q3Wj+XZ+3SwHU2fmeL7fCyCbkt8Z3m4/LKd+3wAcjwX7IRG5ul9R8C6Q60ee1tePbgRcu1NB3kGftE+foeCKg549gFKQfpuz683WRd5ck3R0USscMYwjq4JyopS+X601N2QfRpk34xgBR47NQM5C3JHsI6ooDhrHBNi/calKKqYZKHYAeEXIxUqwP5R4wuyvsJQFyKlLglmexSYJO6fc7PUfcZ0Tv2MT4ko7ztfHhIs4f1QX8le94Ajc4SUjGBZeiz28CdlYfXcX6gTOLUKREnn+U3t8trDiF7OmFnaVCYdGOvea/f32hRfyusLfy4j/q80R1+v5mjgfbHSrq5tL8N82Onfsrv6ITretU1M3M1tXjNmD7DTD8YbWKn68zz6iKZYKmo3qBbZHCnZUN0tqoatKFn/Wwg57ziCDnLX+G9x8mZLgQQXIXVwFpTeoQJcO1k0K//33YBTbr8wmGttvde/TPw==&lt;/diagram&gt;&lt;/mxfile&gt;&quot;}"></div> <script type="text/javascript" src="https://www.draw.io/js/viewer.min.js"></script> </body> </html>
<br/>
####  Functions
---
#####Function List  
1. [int printerStatus();](#printerStatus)
2. [int cursorPosition();](#cursorPosition)
3. [void setCursorPosition(int pos);](#setCursorPosition)
4. [void setFontFace(int font);](#setFontFace)
5. [void setFontSize(int fontSize);](#setFontSize)
6. [void addTextToLine(String text);](#addTextToLine)
7. [void printLine();](#printLine)
8. [void drawLine(int thickness, int verticalMargin, int horizontalMargin);](#drawLine)
9. [void printText(String text);](#printText)
10. [void addSpace(int pixelHeight);](#addSpace)
11. [void addEmptyLines(float lines);](#addEmptyLines)
12. [float lineSpacing();](#lineSpacing)
13. [void setLineSpacing(float f);](#setLineSpacing)

<a id="printerStatus"></a> <!-- a tag is placed to enable linking -->
<br/>
##### int printerStatus();
Returns error code or 0 if no error.  
Possible errorcodes (as listed in PrinterErrorCode enumeration):  
```java
NO_ERROR (0),
VP_VOLTAGE_INITIALIZATION_ERROR (-2),
HEAD_TEMPERATURE_ERROR (-3),
FUSE_BLOWN_ERROR (-4),
OUT_OF_PAPER_ERROR (-5),
PAPER_SENSOR_ERROR (-6),
UNEXPECTED_FIELD_IDENTIFIER_ERROR (-7),
UNEXPECTED_RESPONSE_SIZE_ERROR (-8),
READ_TIMEOUT_ERROR (-9),
READ_WRITE_ERROR (-10),
CANNOT_OPEN_DEVICE_ERROR (-11),
OTHER_ERROR (-99),
DEAD_SERVICE (-101),
COULD_NOT_GET_STATUS (-102);
```

<a id="cursorPosition"></a> <!-- a tag is placed to enable linking -->
<br/>
#####int cursorPosition();  
Returns the position of the cursor .

<br/>
<a id="setCursorPosition"></a> <!-- a tag is placed to enable linking -->
#####void setCursorPosition(int pos);  
Sets the position of the cursor.


> Example  
```java
    void addTextToLine("Apple",  Alignment.Left.ordinal());
    void setCursorPosition(40 * 8);
    void addTextToLine("$5.00",  Alignment.Left.ordinal());
    void printLine();
```

<a id="setFontFace"></a> <!-- a tag is placed to enable linking -->
<br/>
#####void setFontFace(int font);  
Sets fonts face given the enumeration of it.

> Example
```java
printerService.setFontFace( PrinterDefinitions.Font_E.SourceSansPro.ordinal() );
```

<a id="setFontSize"></a> <!-- a tag is placed to enable linking -->
<br/>
#####void setFontSize(int fontSize);  
Sets fontSize to given value.
Note that this function is not effective when a fixed size fonts is selected ( Bitmap array size fonts like "Basic Font 8x8").

<a id="addTextToLine"></a> <!-- a tag is placed to enable linking -->
<br/>
#####void addTextToLine(String text, Alignment alignment);  
Draws given string into line buffer, does not print bitmap automatically. Useful for creating lines that has different fonts and sizes within.  
Alignment enumertaion has following values
```java
    enum Alignment { Left, Center, Right };
```

> If alignment Left is selected, text is added starting from cursor position. Otherwise cursor position is ignored and not incremented.

<a id="printLine"></a> <!-- a tag is placed to enable linking -->
<br/>
#####void printLine();  
Prints buffer for current line.
    
<a id="drawLine"></a> <!-- a tag is placed to enable linking -->
<br/>
##### void drawLine(int thickness, int verticalMargin, int horizontalMargin);  
Draws and prints a horizontal line with given thickness and margins

**thickness:** Vertical thickness of the line in pixels  
**verticalMargin:** The empty space that will be left before and after line, in pixels  
**horizontalMargin:** The horizontal space (on left and right) to be left on the edges of the line

> Horizontal margin should be a multiple of 8 or it will be rounded down.

<a id="printText"></a> <!-- a tag is placed to enable linking -->
<br/>
##### void printText(String text);  
Prints given text, it can be multiline and can contain tabs. Print is excuted immediately, does not require another command to start.

Text can also include styling commands like setFontFace, setFontSize. This enables user to send multiline and multi style text with a single transaction.

Styled text should start with tag `"<s>"`.  You can put styling codes into text  yourself, or use StyledString class which provides functions and processes a member string to send. To see a full implementation and example usage of it, see the example project (All available functionality is commented in StyledString class).

<a id="printBitmap"></a> <!-- a tag is placed to enable linking -->
<br/>
#####void printBitmap(String name, int verticalMargin);  
Prints a preloaded monochrome bitmap file

**name:** name of the preloaded monochrome bitmap file without .bmp extension  
**verticalMargin:** The empty space that will be left before and after bmp picture, in pixels

> Example
```java
    printerService.printBitmap("ykb", 0); // print ykb.bmp with no extra margin
```

<a id="addSpace"></a> <!-- a tag is placed to enable linking -->
<br/>
##### void addSpace(int pixelHeight);  
Leaves a blank space of given height in pixels. Takes effect immediately, not a buffered command.

<a id="addEmptyLines"></a> <!-- a tag is placed to enable linking -->
<br/>
##### void addEmptyLines(float lines);  
Leaves a blank space of given height in lineHeights (1.5 lines, for example).  Takes effect immediately, not a buffered command.

<a id="lineSpacing"></a> <!-- a tag is placed to enable linking -->
<br/>
##### float lineSpacing();
Gets line spacing. Not implemented yet.

<a id="setLineSpacing"></a> <!-- a tag is placed to enable linking -->
<br/>
##### void setLineSpacing(float f);  
Sets line spacing.

<br/>
#### Miscellaneous 
---
##### Subscribing To 'Printer State Changed' Broadcast

In order to check printer status in a event listener style method, an application can subscribe to 'Printer State Changed' broadcast. This can be achieved by following steps:

**1. Create a BroadcastReceiver Class**

```java
public class PrinterBroadcastReceiver extends BroadcastReceiver {
    private static final String TAG = "PrinterBroadcastReceiver";
    @Override
    public void onReceive(Context context, Intent intent) {
        
        String errNoString = intent.getStringExtra("errNo") ;
        if(errNoString != null)
        {
            int errNo = Integer.parseInt(errNoString);
            // Use error no information here
        }

    }
}
```
**2. Subscribe to the Broadcast by create an Instance of the PrinterBroadcastReceiver class**  
This can be achieved by calling the following function in you mainActivity class:
```java
	private void subscribeToPrinterStatusBroadcast()
    {
        BroadcastReceiver br = new PrinterBroadcastReceiver();
        IntentFilter filter = new IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION);
        filter.addAction("android.intent.action.PRINTER_STATUS_CHANGED");
        this.registerReceiver(br, filter);
    }
```

<br/>
#### Example Project
---
Files for example java project is available on [this gitlab page.](https://35.205.196.69/Project400TR/PrinterServiceTest)

<br/>
#### Known Issues
---
* Printer service is a single threaded program for now. It will be problemmatic if multiple programs try to use it simultaneously.
* μF character will be added