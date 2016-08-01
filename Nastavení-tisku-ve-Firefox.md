_In progress._

# Používejte PortableFirefox
Díky tomu si všechno jednou nastavíte a následující stanice obsloužíte jen nakopírováním přenosné instalace.
Stáhněte si českou verzi z [PortableApps](portableapps.com/apps/internet/firefox_portable/localization)

# Pokud chcete používat Firefox i nadále pro běžné surfování
Tím, že budete používat PortableFF není možné zároveň používat klasický Firefox. Jde totiž pustit jen jedna instance. Jde to však lehce vyřešit. Buď na prohlížení budete používat jiný prohlížeč nebo budete spouštět Portable verzi s parametrem -no-remote. Takže třeba takto:

`C:\cesta_k_exe\PortableFF.exe -no-remote`

# Nainstalujte doplněk JS Print Setup
Tento doplněk umožní tisk bez nutnosti potvrzovat tiskový dialog

# Vynucené použití výchozí systémové tiskárny
Firefox používá jako výchozí poslední použitou tiskárnu. Díky tomu se stává, že tisk jde jinam, než potřebuje. Lze vynutit použití výchozí tiskárny v systému.

`about:config`

`print.save_print_settings` nastavit na hodnotu false
