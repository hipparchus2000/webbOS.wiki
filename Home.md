## Support the Project ☕
If you find this tool helpful, feel free to buy me a coffee!

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-Stripe-orange?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white)](https://buy.stripe.com/cNi5kDb0Q5Wp663gdgbjW00)


**__# Welcome to the webbOS wiki!__**

webbOS is an OS written entirely in Rust by Moonshot Kimi K2.5 code. In this development phase of one week it costs $0.
Thereafter $19 a month.

WebbOS comprises UEFI Bootloader, Kernel, and drivers, and then login screen and a browser with Javascript.
The intention is that the browser shows a desktop, and within that there is another browser. 
There will be an appstore from which Progressive Web Apps can be installed.
Initially this is targeting X64 CPUs. I'm thinking of then trying to get it to run on an ARM64 on say a Raspberry Pi.

Days: (note Kimi was not running for the entire day as there is a 100 step limit, and I wasn't around to kick it off again) 
1. Most of the code was written in one evening by Kimi, to the point where the bootloader worked.
2. Debugging the kernel drivers. 
3. got VESA driver working.
4. Fixed an error with the timer interrupt, login screen now shows on VESA.
<img width="955" height="661" alt="image" src="https://github.com/user-attachments/assets/654916b2-d489-4f5c-acc6-b06d9bf5d562" />
run out of usage limit so next tranche will be in 4 days time! 
Aha so used some claude code tokens ($20). Claude fixed the interrupts, then started work on the desktop:

<img width="958" height="677" alt="desktop2" src="https://github.com/user-attachments/assets/edb0b61d-7398-444a-b8ff-60a8bce5e6e2" />


<img width="953" height="600" alt="desktop" src="https://github.com/user-attachments/assets/a9409cea-07fa-41e9-b490-fc8de0381b37" />
