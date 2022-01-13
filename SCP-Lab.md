Lets copy your blast output to your computer.

Open a new terminal. This terminal is currently "talking to" your own computer. It isn't connected to a remote server because we haven't used ssh yet. So we can copy *from* sphinx *to* your laptop.
```
scp yourusername@sphinx.ag.utk.edu:~/blast_examples/cow_vs_human_blast_results.tab .
```

Now you can open the file in a text editor or excel.