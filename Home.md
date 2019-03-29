Welcome to the S3FileRenamer wiki!

I ended up using a combination of 2 commands - 
1 to prune hidden directories - `find . -type d -name '.[^.]*' -prune -exec rm -rf {} +`

then "Detox" 
https://linux.die.net/man/1/detox

This application uses a mapping file - 
https://linux.die.net/man/5/detox.tbl

I patched the "safe" mapping to - 

diff /usr/share/detox/safe.tbl.bak /usr/share/detox/safe.tbl   
```108,111c108,111
< 0x23          '#'
< 0x25          %
< 0x2b          +
< 0x2c          ,
---
> 0x23          _
> 0x25          _
> 0x2b          _
> 0x2c          _
114,115c114,115
< 0x3d          =
< 0x5e          ^
---
> 0x3d          _
> 0x5e          _
117c117
< 0x7e          ~
---
> 0x7e          _
144,145c144,145
< 0x28          -       # (
< 0x29          -       # )
---
> 0x28          (       # (
> 0x29          )       # )
```

This instructs detox to replace special characters with `_'s`
I used this command then to clean the files up.
detox -s "iso8859_1" --special -vr "Scans_DigitalFiles/001. Manuscripts"

(safe actually runs as a part of this clean up, this has the added benefit of clearing out any non-iso8859 characters also)
