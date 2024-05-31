# Setup Instructions for BookLed Experiments on Windows 10

## Overview
This guide provides detailed instructions on setting up a virtual environment named `bookled-env` and installing all necessary dependencies to run the BookLed experiment code on Windows 10.

## Prerequisites
- Ensure Python is installed on your system. Download and install Python from [python.org](https://www.python.org/). Select the installation option "Add Python to PATH".

## Steps

### 1. Create and Activate Virtual Environment
Open Command Prompt and execute the following commands to create and activate a virtual environment:

```sh
python -m venv bookled-env
.\Scripts\Activate
```

### 2. Upgrade pip
Ensure that you have the latest version of `pip`:

```sh
pip install --upgrade pip
```

### 3. Install ffmpeg (experiments with MP3 audio)
For experiments with MP3 audio, You need to install `ffmpeg`, which is required by `pydub` for audio file conversion. Follow these steps:

#### 3.1 Install ffmpeg-downloader
Install `ffmpeg-downloader` using pip:

```sh
pip install ffmpeg-downloader
ffdl install --add-path
```

This command will download and install FFmpeg binaries and add them to your system PATH.

#### 3.2 Manually Add FFmpeg to the Virtual Environment
If the above step doesn’t add FFmpeg to the virtual environment, do the following:

1. Navigate to the directory where `ffmpeg` binaries were installed (usually `C:\Users\<YourUserName>\AppData\Local\ffmpegio\ffmpeg-downloader\ffmpeg\bin`).
2. Copy `ffmpeg.exe` and `ffprobe.exe`.
3. Paste them into the `Scripts` directory of your virtual environment (`bookled-env\Scripts`).

### 4. Install Python Dependencies
Install all necessary Python libraries using pip:

```sh
pip install pyaudio
pip install pydub
pip install pyserial
pip install requests
pip install python-dotenv
pip install openai
pip install ffmpeg-downloader
```

### 5. Install Additional System Dependencies for PyAudio
For `pyaudio`, you might need to install additional system dependencies:

#### 5.1 Download PortAudio
Download the PortAudio binaries for Windows from the [PortAudio website](http://files.portaudio.com/download.html) and follow the installation instructions provided.

#### 5.2 Install PyAudio
Use pip to install `pyaudio` from the precompiled binaries if the standard installation fails. Download the appropriate `.whl` file from [PyAudio Binaries](https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio) and install it:

```sh
pip install <path_to_downloaded_whl_file>
```

Replace `<path_to_downloaded_whl_file>` with the path to the downloaded `.whl` file.

### 6. Environment Configuration
Create a `.env` file in the root directory of your project and add your OpenAI API key:

```
OPENAI_API_KEY=your_openai_api_key
```
### 7. Download jupyter notebooks
1. Open the GitHub repository link. For example: [GitHub Link](https://github.com/robotoons/BookLed/blob/main/codes/jupyter%20notebooks/BookLed%20Experiment%201%20(Hello%20Owl!).ipynb)
2. Click on the `Raw` button to view the raw file.
3. Right-click on the page and select `Save as...` to download the file to your local machine in the `bookled-env` folder .

### 8. Run the Notebook
Now you should be able to run the provided code within your `bookled-env` virtual environment. Ensure the virtual environment is activated:

```sh
bookled-env\Scripts\activate
jupyter notebook
```

inside jupter execute the desired notebook.

## Summary of Commands
Here is a summary of all commands in sequence:

```sh
# Create and activate virtual environment
python -m venv bookled-env
bookled-env\Scripts\activate

# Upgrade pip
pip install --upgrade pip

# Install dependencies
pip install pyaudio
pip install pydub
pip install pyserial
pip install requests
pip install python-dotenv
pip install openai
pip install ffmpeg-downloader
ffdl install --add-path

# Install PyAudio from precompiled binaries if necessary
pip install <path_to_downloaded_whl_file>
```

By following these steps, you should be able to set up your environment and run the BookLed experiment codes without issues.
