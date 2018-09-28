1. Go to the `Vagrant` folder .
2. Edit the file called `Vagrantfile`.
    1. Change the box if you like, or use Ubnutu 18.04.
    2. Change `config.vm.provider` to your VM Provider.
    3. Change the memory if you like.
    4. **Set up the synced folders**. Change the `C:\User` to the absolute path of your Web folder.
    5. Change the ip of the box if you like.
3. Use `vagrant up` in the terminal to start your box.
4. At the first start vagrant will download all needed files
5. To get the terminal of the box use `vagrant ssh`.
6. To exit the box use `exit` in the terminal line of your VM.
7. To stop the box simple run `vagrant halt` in the Vagrant folder.
8. The `vagrant` commands can only be used in the Vagrant folder.
9. Congratulations. All done.