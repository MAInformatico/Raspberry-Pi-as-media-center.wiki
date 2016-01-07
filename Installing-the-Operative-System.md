I like free software and I try to use always that it's possible so I'll use Raspbian in this case.

(We will work from Linux on a computer with memory card reader SD)

First step: We need to download an ISO. You use this link: https://www.raspberrypi.org/downloads/raspbian/
Then Extract the ISO file from the ZIP file when the download has been finished.

Second step: Type the command: "df -h" before connect your SD memory card to the computer using the memory card reader.

Third step: Retype the previous command and find the ID of your SD memory card.

Fourth step: Type the command: dd if=(path of your ISO file) of=(path of your SD memory card) Then wait some minutes while your files are copied to the SD memory.

After that just connect your SD memory in the Raspberry Pi and turn on.