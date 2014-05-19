# Todo
## Device
deviceGetInterfaceFunction(char header,int mode,BOOL fillDeviceArgumentList);
Changer le commentaire, ne retourne pas un nombre supérieur à 0 si le device gère le char passé en entrée, mais retourne la longueur de la chaine attendue.