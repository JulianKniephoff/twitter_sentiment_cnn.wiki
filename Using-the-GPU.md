In order to make use of the GPU, you have to tell Theano about it. This can be done in two ways:

# Using environment variables

`THEANO_FLAGS=device=gpu,floatX=float32`

# Using the configuration file

Put the following into `~/.theanorc`:

    [global]
    device = gpu
    floatX = float32