In order to use Theano, Python has to be built with the `-fPIC` compiler option.

Using pyenv, this can be achieved as follows:

    env PYTHON_CONFIGURE_OPTS="--enable-shared" pyenv install <version>