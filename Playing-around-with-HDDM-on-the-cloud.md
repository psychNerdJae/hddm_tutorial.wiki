Here's how to set up Google Colab for the HDDM tutorial.

1. While logged into a Google account, visit the following website to [set up a Google Colab account](https://colab.research.google.com/). That is pretty much an automatic process once you visit the link.

2. If you're in my workshop group, I've prepared some materials that we'll be going through, including some sample data and scripts. Download the files in this GitHub repository, then upload them to your Google Drive account (in the top level of your Drive, please).
  - If you're familiar with GitHub already, the easiest method is to fork/clone this repo.
  - For those of you who are new to GitHub, just click on the "Code" button towards the top of the page, then click "Download ZIP".

3. Keep reading, but don't move on to step 4. *Right before* the HDDM workshop begins (regardless of whose group you're in), run a notebook code block containing the commands in step 4. This takes a few minutes. If you close out of your Colab session, you'll have to reinstall these packages, so there's no sense in doing it ahead of time.

4. Install the packages. Note that this installs the packages to the notebook in the cloud – nothing is downloaded/installed to your computer. But, it does take a few minutes (or longer, depending on your internet connection).
  - If you're in my workshop group, the following commands are already part of the notebook we'll be working from. Just go ahead and run this code.
  - If you're not in my workshop group, you can use the Google Colab interface to create a new Python notebook. Instructions are below.

In the first cell, copy/paste/run the following code:
```
!pip install pymc
!pip install kabuki
!pip install hddm
```

Then, give your notebook permission to access your Google Drive. You can do this in a new code block by copy/pasting and then running the following code:
```
from google.colab import drive
drive.mount('/content/drive')
```

The output will give you a URL that you click on to give Colab access to your Drive. After this is done successfully, you can access any files you have on your Google Drive using filepaths that look like this:

`'/content/drive/My Drive/HDDM Tutorial/JustCon3_ddm.csv'`

...and that's pretty much it! From there, you can use the Google Colab notebook just like you'd use a Jupyter notebook. This should mean that you're able to follow along without any difficulty.