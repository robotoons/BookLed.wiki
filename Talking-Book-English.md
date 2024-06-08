### BookLed Experiment 2 (Talking Book!)" jupyter notebook Code
#### 1) Installing Python on Windows
1. Download the latest Python installer from the [official Python website](https://www.python.org/downloads/).
2. Run the installer.
3. Make sure to check the box "Add Python to PATH" before proceeding with the installation.
4. Follow the on-screen instructions to complete the installation.
#### 2) Creating a Python Environment
1. Open a Command Prompt or PowerShell window.
2. Navigate to the directory where you want to create your environment.
3. Run the following command to create a new virtual environment (replace `myenv` with your desired environment name):
   `python -m venv myenv`
Activate the virtual environment:
   For Command Prompt:
   `myenv\Scripts\activate`

For PowerShell:
   `.\myenv\Scripts\Activate`


#### 3) Copying the Jupyter Notebook from GitHub to the Environment
**Manual Method:**
[Talking Book English](https://github.com/robotoons/BookLed/blob/main/codes/jupyter%20notebooks/BookLed%20Experiment%202%20(Talking%20Book!)%20-%20ENGLISH.ipynb).
Click on the "Raw" button to view the raw notebook file.
Save the file to your local machine with a .ipynb extension.
**Using Git:**
Open a Command Prompt or PowerShell window.
Navigate to your desired directory. 
Run the following command to clone the repository:
```bash
git clone https://github.com/robotoons/BookLed.git
```

Navigate to the directory containing the notebook:
```bash
cd BookLed/codes/jupyter notebooks/
```

#### 4) Installing All Dependencies in the Environment with Pip
Ensure your virtual environment is activated.  
Navigate to the directory containing the Jupyter notebook.  
Install the required dependencies using pip:
```bash
pip install pyserial pydub pyaudio requests jupyter
```

#### 5) Activating the Environment and Running the Jupyter Notebook
Ensure your virtual environment `myenv` is activated.  
Navigate to the directory `myenv` containing the Jupyter notebook.  
Start the Jupyter notebook server:
```bash
jupyter notebook
```
In your browser, open the `BookLed Experiment 2 (Talking book!).ipynb` notebook.


#### 6) Explanation of How the Code Works
- **Downloading MP3s:** The function `download_mp3` downloads an MP3 file from a specified URL and saves it to a temporary directory.
- **Reading Serial Data:** The function `read_last_page_number` continuously reads data from the serial port, extracting the last page number.
- **Playing Audio:** The function `play_audio` converts an MP3 file to WAV format and plays it using the PyAudio library.
- **Threaded Audio Playback:** The function `play_mp3_in_thread` starts audio playback in a separate thread.
- **Main Loop:** The main loop continuously reads the current page number, stops any ongoing audio, downloads the corresponding MP3 file, and starts playback of the new MP3 file.

This code integrates serial communication to read page numbers and plays corresponding audio files using threading for seamless audio management.
