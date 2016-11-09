_In progress._

# Proč testovat a podepisovat opravy?
Určitě se shodneme, že chceme mít Kohu bez chyb a s rostoucím počtem nových funkcionalit. Jenže to se neobejde bez hlášení chyb, ale hlavně bez testování oprav, případně nového kódu. Uvědomte si, že nemá smysl kritizovat nějakou existující chybu nebo absenci nějaké funkce. Dokud se o nich nedozví vývojáři, nestane se logicky vůbec nic. To, jak bude systém dobře fungovat máme tedy v rukou my, uživatelé.
K testování se dají použít tzv. [Sandboxy](https://wiki.koha-community.org/wiki/Sandboxes) nebo GIT. Sandboxy jsou snadnou cestou, ale komplexnější opravy se přes ně otestovat většinou stejně nedají. Přikláníme se tedy k té druhé možnosti, tedy GITu.

_Tip: Pokud si chcete o GIT nastudovat více informací, vhodným zdojem je [e-kniha](https://knihy.nic.cz/files/nic/edice/scott_chacon_pro_git.pdf) od CZ-NIC._

# Postup testování ve Virtualboxu
Abychom vám celý postup zjednodušili, připravili jsme aplianci pro Virtualbox. Pokud nemáte ještě účet do Koha Bugzilly, [zřiďte si jej zde.](https://bugs.koha-community.org/bugzilla3/createaccount.cgi) 

## Příprava prostředí pro testování
* [stáhněte](https://www.virtualbox.org/wiki/Downloads) a naintalujte si poslední verzi Virtualboxu
* stáhněte si aplianci [Koha DevBox](https://owncloud.cesnet.cz/index.php/s/7Afz4xBe55WwBqn)
* naimportujte ji do Virtualboxu
* spusťte DevBox
* poznamenejte si hesla (správce root/root, uživatel koha/koha)
* přihlaste se do DevBoxu buď přímo ve Virtualboxu (root/root) nebo přes SSH (ssh koha@IP_DEV_BOXu)

Nastavte GIT
* zadejte `git config --global user.name "vaše jméno"`
* zadejte `git config --global user.email "vas@email.com"`
* zadejte`git config --global bz-tracker.bugs.koha-community.org.bz-user uživatelské jméno Bugzilla`
* zadejte `git config --global bz-tracker.bugs.koha-community.org.bz-password heslo do Bugzilly`

## Testujeme = zanecháváme svoji stopu v Koha komunitě
Nyní máte připravené prostředí a můžete přistoupit k samotnému testování. Vždy se dodržte "Test plan" (testovací plán), který by měl připravit tvůrce funkcionality nebo opravy. Pokud chybí raději požádejte tvůrce, aby jej vytvořil. Jen on ví, co se v kódu měnil a musí se tedy vyzkoušet.

* najděte se bug, který chcete testovat
* TO DO

**Pomohl vám tento návod?** Sdílejte také své zkušenosti na KohaCZ wiki. Pomůžete ostatním.
