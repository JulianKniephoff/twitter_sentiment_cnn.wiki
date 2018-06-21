If you get an error to the effect that the program can not access the CUDA device/the GPU, it might help to run some CUDA program as root first. This can most simply be achieved using the following command:

```
sudo THEANO_FLAGS=device=gpu,floatX=float32 python3 -c "import theano"
```

Here, you should replace `gpu` with the device the error message is complaining about.

You might also look at [this StackOverflow](http://stackoverflow.com/a/29172013/1610268) for a potential permanent solution; however, I have not tried this myself.