### BookLed Experiment 1 (Hello Owl!)" jupyter notebook Code

This wiki page provides step-by-step instructions for setting up and running the Hello Owl Jupyter notebook code from this GitHub repository.

## 1) Copying the Jupyter Notebook Code from GitHub to Your Environment

### Manual Download

1. Open the GitHub repository link: [GitHub Link](https://github.com/robotoons/BookLed/blob/main/codes/jupyter%20notebooks/BookLed%20Experiment%201%20(Hello%20Owl!).ipynb)
2. Click on the `Raw` button to view the raw file.
3. Right-click on the page and select `Save as...` to download the file to your local machine.

### Using Git

1. Open your terminal (or Git Bash if on Windows).
2. Navigate to the directory where you want to clone the repository:
   ```bash
   cd /path/to/your/directory
   ```
3. Clone the repository:
   ```bash
   git clone https://github.com/robotoons/BookLed.git
   ```
4. Navigate to the specific directory containing the Jupyter notebook:
   ```bash
   cd BookLed/codes/jupyter notebooks
   ```

## 2) Installing All Dependencies in the Environment with pip

1. Open your terminal.
2. Navigate to the directory containing the Jupyter notebook if you haven't already:
   ```bash
   cd /path/to/BookLed/codes/jupyter notebooks
   ```
3. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv myenv
   ```
4. Activate the virtual environment:
   - On Windows:
     ```bash
     myenv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source myenv/bin/activate
     ```
5. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   If `requirements.txt` is not provided, manually install the necessary packages:
   ```bash
   pip install pyserial jupyter
   ```

## 3) Activating the Environment and Running the Jupyter Notebook

1. Ensure your virtual environment is activated.
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. In the Jupyter Notebook interface, navigate to the directory containing your downloaded notebook file (`BookLed Experiment 1 (Hello Owl!).ipynb`) and open it.

## 4) Explanation of How the Code Works

The provided Python code reads data from a serial port, extracts page numbers from the data, and continuously displays the latest page number.

### Code Breakdown

- **Serial Configuration**:
  ```python
  import serial

  ser = serial.Serial(
      port='COM4',
      baudrate=9600,
      bytesize=serial.EIGHTBITS,
      parity=serial.PARITY_NONE,
      stopbits=serial.STOPBITS_ONE,
      timeout=1
  )
  ```
  The serial port is configured with specific parameters such as port number, baud rate, byte size, parity, stop bits, and timeout.

- **Function: `read_last_page_number`**:
  ```python
  def read_last_page_number():
      while True:
          line = ser.read_until().decode('utf-8').strip()
          clean_line = line.replace('\r', '').replace('\n', '')
          pages = clean_line.split('P:')
          last_page = None

          for page in pages:
              if page:
                  try:
                      page_number_hex = page.strip()
                      page_number_dec = int(page_number_hex, 16)
                      last_page = page_number_dec
                  except (ValueError):
                      print("Error: invalid value")
                      continue

          if last_page is not None:
              return last_page
  ```
  This function reads data from the serial port, cleans it, splits it by the delimiter `P:`, and extracts the last valid page number in hexadecimal format. It converts the hex value to decimal and returns it.

- **Main Loop**:
  ```python
  try:
      while True:
          page_number = read_last_page_number()
          print(f"Current Page: {page_number}")
  except KeyboardInterrupt:
      print("Program interrupted")
  finally:
      ser.close()
  ```
  The main loop continuously calls `read_last_page_number` and prints the current page number. It handles keyboard interrupts to gracefully stop the program and ensures the serial port is closed upon termination.

By following these instructions, you should be able to set up the environment, install necessary dependencies, run the Jupyter notebook, and understand the functionality of the provided code.
