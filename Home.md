*testfile.txt* is created in commit https://github.com/eloekset/TestAutoCRLF/commit/ecb6fd1aebdf5d385045b5cf5f28f5fcfbe9a991 from a **Windows** machine using **core.autocrl = true**

I opened it in Notepad++ to investiagte line endings after it was added and committed to the git repo.

![](http://i.imgur.com/d5luQaw.png)

It clearly contains CRLF as expected on a Windows machine.

As Paolo Perrotta explains in this video (https://vimeo.com/146478456) running the following command will output the git internal storage contents of the same file:

`git cat-file d039c2 –p >> c:\temp\_d039c2.txt`

![](http://i.imgur.com/85bBXOv.png)

It clearly contains LF as expected, since git should convert to LF when **core.autocrlf = true**.

I then cloned the repo on another **Windows** machine using **core.autocrlf = false**. I opened the file in Notepad++ to investigate line endings on that machine, and it contains LF, which is expected since git should not convert the internal format when **core.autocrlf = false**.

![](http://i.imgur.com/cRI0gQH.png)