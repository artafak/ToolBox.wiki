
## Prérequis    

### Environnement virtuel Python    
`python3 -m venv venv`    
`source venv/bin/activate`    

`pip install --upgrade setuptools`     
`apt-get install python2-dev`     
`pip install pycryptodome && pip install distorm3`    


## Installation     
`git clone https://github.com/volatilityfoundation/volatility.git`    
`cd volatility`    
`python2 setup.py install`    


## Utilisation      

Analyser le fichier dump et en extraire les informations principales    
NB : Le PROFILE de l'image est important !    
`python2 vol.py imageinfo -f <fichier.dump>`     

**Afficher les variables d'environnement**     
`python2 vol.py --profile=Win10x64_19041 -f <fichier.dump> cmdline`    

**Analyser les processus**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> pslist`    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> pstree`    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> psscan`  
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> psxview`      

**Dumper un processus via son PID**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> memdump -p XXXXX --dump-dir .`      

**Dumper les DLL associées avec le processus XXXXX**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> dlllist -p XXXXX`     

**Trouver les hashs**       
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> hashdump`    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> lsadump`    

**Detecter automatiquement des processus malveillants** avec le plugin Malfind    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> malfind`    

**Afficher les connexions réseau**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> netscan`    

**Chercher des fichiers**      
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> filescan`    

**Dumper un fichier spécifique avec son numéro d'offset**      
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> dumpfiles --dump-dir=. -Q 0x000000007f7cb980`    

**Utiliser le module _svcscan_ pour afficher les détails sur les services**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> filescan`    

**Ruches du registre**
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> hivelist`    

**Vérifier les persistances**
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> printkey -K 'Software\Microsoft\Windows\CurrentVersion\Run'`    

**Historique d'Internet Explorer** (IEHistory)    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> iehistory`    

**Dumper la base de registre complète**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> dumpregistry -D regdump/`    

**Shellbags**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> shellbags`    

**Historique de l'invite de commandes**    
`python2 vol.py --profile=<PROFILE> -f <fichier.dump> cmdline`        



***

Le plus simple reste d'utiliser **REMnux**    
[**REMnux:** _A Linux Toolkit for Malware Analysis_](https://docs.remnux.org/install-distro/get-virtual-appliance)        
Username: remnux    
Password: malware    

Passer le clavier en français : `setxkbmap fr`    
Changer le mot de passe root : `sudo passwd root`    

Installer volatility 2
