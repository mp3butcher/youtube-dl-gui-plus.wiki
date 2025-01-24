![Screenshot from 2025-01-10 17-21-41](https://github.com/user-attachments/assets/9be576b1-8a58-4602-a498-aaab11516312)

When scanner activated the first time, you'll need to install mitmproxy authority certificate (cf image) 
![Screenshot from 2024-10-07 16-37-04](https://github.com/user-attachments/assets/3fb3bb86-d5a8-44d8-ab8e-05429bd8fb4c)

To download certificate, you'll need to use the proxy connection

For this, I recommend to use a browser proxy switcher extension such as [this extension](https://chromewebstore.google.com/detail/proxy-switcher/iejkjpdckomcjdhmkemlfdapjodcpgih?hl=fr) to easily enable/disable proxy usage while browsing 

Set it up proxyhost=localhost,port=15930,type=socks5

(Note you can change proxy type adding [mode](https://docs.mitmproxy.org/stable/concepts-options/#mode) option to mitm arguments in settings)

You can next download certificates in various formats according the plateform you choose
![Screenshot from 2025-01-10 16-56-54](https://github.com/user-attachments/assets/fcb5713d-c978-45b1-a71d-5038acf487f2)

Depending on your plateform, you can then follow mitm instructions to set certificate as root authority on your system.
However, I recommend to restrain the installation of a certificate to the browser.
For example, under windows on firefox there's a settings to install your own certificates.

If certificate installation worked you'll be able to browse internet through the proxy as usual.