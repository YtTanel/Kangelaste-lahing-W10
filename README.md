# EE:



* Tõmba alla BH.iso: https://archive.org/download/eestikeelsed\_arvutimangud/BH.iso
* Maunti virtuaalne ISO arvuti külge ja jooksuta ainult setup.EXE
* Tee läbi paigaldus protsess
* Tõmba alla dxwrapper.zip: https://github.com/elishacloud/dxwrapper/releases
* Ekstrakti .zip fail ja kopeeri 3 faili: dxwrapper.ini, dxwrapper.dll ja d3d8.dll
* Kleebi failid C:\\Program Files (x86)\\BattleOfHeroes\\ kataloogi
* Ava administraatorina Notepad ja ava dxwrapper.ini fail
* Muuda \[Compatibility] tulbas D3d8to9 = 1 ja salvesta muudatused
* Tõmba endale alla Dxwnd: https://sourceforge.net/projects/dxwnd/
* Ekstrakti dxwnd allalaadimis kaust (WinRAR-i on vaja .rar ekstraktimiseks)
* Ava dxwnd.exe
* Vali **Edit** -> **Add**, lisa nimi ja **Path** lahtrisse läheb C:\\Program Files (x86)\\BattleOfHeroes\\Battle.exe
* Liigu **DirectX** lehele ja vali *DirectX Version Hook* dropdown-ist DirectX 8

