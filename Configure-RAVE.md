Key word:

```
rave::rave_options()
```

<hr />

**This section tells you how to configure `RAVE` for your own projects.**

After installing `RAVE`, if you type `init_app()`, `RAVE` will launch an example module called `Condition Explore` in your default browser, with a demo subject `Subject_RAVE_Demo`. If you ask questions such as "how can I use RAVE on my data?" or "How am I going to mount a module?". Then you probably want to read this section.

# Data Repository

If you go to your home folder (usually under `~/`, in MacOS, you can type `Command`(&#8984;)+`Space` to open your spotlight, type `~/` and press `Enter`. In Windows, it's probably located at `C:\Users\[username]\` or `C:\Users\[username]\Documents\`), there are two folders `rave_modules` and `rave_data`. `rave_data` is your data repository.

Open `rave_data`, and you will see two sub-folders `data_dir`, `raw_dir`. 

`data_dir` will be handled by RAVE and you don't need to worry too much about it. The only two situations when you will need to change it is when you want to add `SUMA` files, or when you are adding epoch files. There are two articles telling you how to [enable SUMA](rave-for-suma) and how to [create epochs](preprocess#epoching-raw-data).

`raw_dir` is the folder where you put your raw subject files. There is a `Subject` folder in it. The folder name is your subject code. Inside of this folder, there is an block folder `008` and within block folder, you have six sample files with name `SubjectDatafile008_ch[1-6].mat`




Then you need a little bit of work telling `RAVE` to 

# Global Variables

To use RAVE on your data, 