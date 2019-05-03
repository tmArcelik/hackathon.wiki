### Introduction

Printer service is a service which provides a simplified api for printer related operations. It processes requests from users, manipulates data into a format which can be used by printer MCU.  It is written using C++ and it uses Linux File Socket, Binder, Broadcast/Subscribe (Limited to Status Change Event) IPC methods.

### General Structure

Here is a diagram of general structure of the printer service:

![](https://raw.githubusercontent.com/tmArcelik/hackathon/master/doc/printer/printerService.png)
 
 **Status Broadcasting Thread**: This thread is defined and run in PrinterService.cpp. It creates a [Android Broadcast](https://developer.android.com/guide/components/broadcasts) which notifies subscribers when printer status changes. See example usage in [example Java project](https://35.205.196.69/Project400TR/PrinterServiceTest).
  
 **Binder Listener**: This thread listens requests via binder IPC. See: [Android Binder](https://developer.android.com/reference/android/os/Binder), [Usage from a Java Application](http://10.134.120.26:8082/tokendoc/pos-projects/400tr/sw/printer-service/printer-driver-usage).
 
 **Socket Listener**: This thread listens requests Unix Socket IPC. See: [Example NDK Project](https://35.205.196.69/Project400TR/NDK_PrinterServiceClientExample)
 
 **Mutex**: Requests made via socket listener, via binder listener and periodic status checks by broadcasting thread are handled in an atomic way. That is, once a thread accesses the printer, operation cannot be interrupted by other threads.
 
 **Print Helper**: This class handles communication with printer MCU via USB. It processes requests into a format that is meaningfull for printer MCU, and prepares responses from MCU to be send back to user. For example, when a string is send by a user to be printed, printHelper converts string into a bitmap in accordance with selected font size and font face with the help of fontUtil and bitmapBuffer classes. Then it sends each line of produced bitmap to MCU with a print command.
 
 **Bitmap Buffer**: This class is used to hold proccessed binary data which will be send to printer line by line. In other words, it is used to encapsulate bitmap related functionality. Print helper uses one BitmapBuffer object to process one line of text at a time. To move on to a new line, it calls clean function of Bitmap buffer and reuses this object. That is, only one BitmapBuffer object is used to print multiple line of text. This is to avoid overuse of memory in case of a huge text input.  
 Note: In case a of printing a bmp file, a seperate Bitmapbuffer object is created for it.
 
 
 **Font Util**: To be defined
 
 
  **Printer MCU**: to be defined  
 