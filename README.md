# 🔐 LAB 14 — Bypass Root Detection sur Android avec Frida

## 🎯 Objectif

Ce lab a pour but de comprendre comment contourner la détection de root dans une application Android en utilisant **Frida**.

---


---

## 🧰 Prérequis

* Python installé
* Frida et frida-tools installés
* ADB installé
* Émulateur Android ou téléphone avec USB Debug activé
* Application cible (ex: DIVA)

---

## ⚙️ Étape 1 — Vérification de l’environnement

```bash
frida --version
adb devices
```

---

## ⚙️ Étape 2 — Lancer frida-server

```bash
adb -s emulator-5556 push frida-server /data/local/tmp/
adb -s emulator-5556 shell chmod 755 /data/local/tmp/frida-server
adb -s emulator-5556 shell "/data/local/tmp/frida-server -l 0.0.0.0"
```

---

## ⚙️ Étape 3 — Vérifier la connexion

```bash
frida-ps -Uai
```

---

## ⚙️ Étape 4 — Script de bypass root

Créer le fichier `bypass.js` :

```javascript
Java.perform(function () {

    console.log("[+] Root Bypass Loaded");

    // 1. Bypass Build.TAGS
    try {
        var Build = Java.use("android.os.Build");
        Build.TAGS.value = "release-keys";
        console.log("[+] Build.TAGS bypass");
    } catch (e) {}

    // 2. Bypass File.exists
    try {
        var File = Java.use("java.io.File");
        File.exists.implementation = function () {
            var path = this.getAbsolutePath();
            if (path.includes("su") || path.includes("busybox")) {
                console.log("[+] Blocked file check: " + path);
                return false;
            }
            return this.exists();
        };
    } catch (e) {}

    // 3. Bypass Runtime.exec
    try {
        var Runtime = Java.use("java.lang.Runtime");
        Runtime.exec.overload('java.lang.String').implementation = function(cmd) {
            if (cmd.includes("su") || cmd.includes("busybox")) {
                console.log("[+] Blocked command: " + cmd);
                return this.exec("echo");
            }
            return this.exec(cmd);
        };
    } catch (e) {}

});
```

---

## ⚙️ Étape 5 — Injection avec Frida

```bash
frida -U -f jakhar.aseem.diva -l bypass.js
```

---

## 🖼️ Résultat de l’injection

<img width="1336" height="472" alt="15" src="https://github.com/user-attachments/assets/908db10b-2a3f-4a3e-96d7-2f1b7b01ea92" />

---

## 🖼️ Script utilisé

<img width="883" height="877" alt="14" src="https://github.com/user-attachments/assets/61105450-910a-4d62-a7ed-aee19b01ef91" />

---

## ✅ Résultat attendu

* Script injecté avec succès
* Logs visibles dans le terminal
* Détection de root contournée dans l’application

---

## 🧠 Conclusion

Ce lab montre comment :

* Utiliser Frida pour l’analyse dynamique
* Hooker des fonctions Android sensibles
* Contourner les mécanismes de détection de root

---

