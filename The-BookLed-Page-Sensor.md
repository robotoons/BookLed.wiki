# The BookLed Page Sensor

The technological core of the BookLed is a page identification sensor: using a system of NdFeB (Neodymium Iron Boron) magnets (not visible to the user), the book is able to recognize which page the user is reading and detect the turning from one page to the next.

The information from the page is then used:
- To activate light effects which follow what is going on in the story.
- To activate sound effects related to what is happening on the page.
- To send the page code to the PC through a USB connection.

The bookled outputs the page code through the USB using the following format: `P: xx` (00 ≤ xx ≤ 0C hexadecimal value). The identified page number can range from 1 to 12 (0C hexadecimal). The page code is terminated with CRLF (0D 0A). The page code can be output on:
- The page transition or
- Approximately every 2 seconds (see AUTO SHOW PAGE command).