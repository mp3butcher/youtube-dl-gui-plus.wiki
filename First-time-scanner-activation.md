![Screenshot from 2025-01-10 17-21-41](https://github.com/user-attachments/assets/9be576b1-8a58-4602-a498-aaab11516312)

When scanner activated the first time, you'll need to install mitmproxy authority certificate (cf image) 
![Screenshot from 2024-10-07 16-37-04](https://github.com/user-attachments/assets/3fb3bb86-d5a8-44d8-ab8e-05429bd8fb4c)

To download certificate, you'll need to use the proxy connection

For this, I recommend to use a browser proxy switcher extension such as [this extension](https://chromewebstore.google.com/detail/proxy-switcher/iejkjpdckomcjdhmkemlfdapjodcpgih?hl=fr) to easily enable/disable proxy usage while browsing 

Set proxy extension up : 
- host=localhost
- port=15930
- type=socks5

Note that you can change mitmproxy port and arguments (cf [mitmproxy options](https://docs.mitmproxy.org/stable/concepts-options/#mode)) in settings.

You can next download certificates in various formats according the plateform you choose
![Screenshot_20240511_160953](https://github.com/user-attachments/assets/73c8730d-818d-425b-930e-dfe709aab85a)

Depending on your plateform, you can then follow mitm instructions to set certificate as root authority on your system.

However, I recommend to restrain the installation of a certificate to the browser.

For example, under windows on firefox there's a settings to install your own certificates ([external link](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/configuring_authentication_and_authorization_in_rhel/proc_importing-personal-certificate-for-authentication-in-firefox_assembly_configuring-applications-for-a-single-sign-on#proc_importing-personal-certificate-for-authentication-in-firefox_assembly_configuring-applications-for-a-single-sign-on)).

If certificate installation worked you'll be able to browse internet through the proxy as usual.