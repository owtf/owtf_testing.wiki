Before installing ``owtf_testing``, you need to have a working ``OWTF`` version installed. In order to know how to install ``OWTF``, please refer to the [installation page of the project](https://owtf.github.io/download/).

# Clone

Then you need to clone ``owtf_testing`` into your ``owtf`` directory by running the following commands:

```bash
$ cd your_owtf_path/
$ git clone https://github.com/DePierre/owtf_testing.git
```

# Dependencies

Finally in order to be able to run the test suites, ``owtf_testing`` needs some python non-standard libraries to be installed. These dependencies have been gathered into the [``owtf_testing.pip``](https://github.com/DePierre/owtf_testing/blob/master/owtf_testing.pip) file.

You must use the following command in order to install them:

```bash
$ pip2 install -r ./owtf_testing/owtf_testing.pip
```