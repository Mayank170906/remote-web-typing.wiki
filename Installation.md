# 💻 Installation

## Requirements

* Python 3.12+
* Flask
* PyAutoGUI
* Pyperclip
* Keyboard
* Pillow

All dependencies are listed in the `pyproject.toml` file.

## Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Mayank170906/remote-web-typing.git](https://github.com/Mayank170906/remote-web-typing.git)
    cd remote-web-typing
    ```

2.  **Create and activate a virtual environment** (recommended):

    * **For Windows:**
        ```bash
        python -m venv venv
        .\venv\Scripts\activate
        ```
    * **For macOS/Linux:**
        ```bash
        python3 -m venv venv
        source venv/bin/activate
        ```

3.  **Install the project and its dependencies:**
    The `pip install .` command will read the `pyproject.toml` file and install the project along with all required packages.
    ```bash
    pip install .
    ```