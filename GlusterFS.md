## Zdroje informací

* [GlusterFS Storage Cluster on CentOS 7](https://wiki.centos.org/HowTos/GlusterFSonCentOS)
* [Manuál z ČVUT](https://support.dce.felk.cvut.cz/mediawiki/index.php/GlusterFS)
* [Diskuse k odkazu na výše uvedený manuál](http://www.abclinuxu.cz/blog/kenyho_stesky/2015/2/glusterfs-3.6-a-par-blbosti-kolem)
* [How to add new brick to replicated GlusterFS volume on Linux](https://www.cyberciti.biz/faq/howto-add-new-brick-to-existing-glusterfs-replicated-volume/)

## Prezentace

* [GlusterFS - škálované síťové úložiště](https://www.download.zcu.cz/public/Prezentace/seminare_CIV_2013/KIV-PD_JanStrnadek-GlusterFS.pdf)

## Možná rozložení

Gluster podporuje následující rozložení, která je možné zprovoznit i na jednom stroji.

* Distributed volume – volume je rozloženo přes skupinu bricků. Pro každý soubor platí, že jeho data existují právě na jednom bricku. Toto rozložení použijeme v okamžiku, kdy chceme výhradně škálovat.

* Replicated volume – volume je replikováno na více bricků, každý soubor se nachází na všech briccích. Toto rozložení použijeme, je-li prioritou High-Availability.

* Stripped volume – volume je rozloženo přes skupinu bricků s tím, že narozdíl od Distributed volume může být jeden soubor uložen napříč bricky. Toto rozložení použijeme, je-li třeba ukládat soubory větší, než jsou velikosti disků na strojích.

* Distributed Striped volume – kombinace s důrazem na výkon a obrovské soubory.

* Distributed Replicated volume – kombinace, jedná se v podstatě o RAID 10.

* Geo-replication – asynchronní jednosměrná replikace. Cílový stroj nemusí být připojen do clusteru.
