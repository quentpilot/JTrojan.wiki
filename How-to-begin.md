> How to test
- To be on Linux, for example.
- Compilation run and works in command-line so you only need to install JDK8.
- Execute root make.sh script and wait... that's all.
- If you want to see or edit main class instanciations, open Trojan/Installer/Install.java file and hack it as you want.


> This is the current last JTrojan repository tree:

- make.sh => compile and execute JTrojan program
- clear.sh => clear some temporary files into repositories

- **Trojan**/<br>
- -- Connect/
- ---- Connection.java
- ---- Server.java
- ---- Client.java
- -- Installer/
- ---- Install.java
- ---- Trojan.java
- ---- Infos.java
- -- Transfert/
- ---- ITransfert.java
- -- Tools/
- ---- Builder.java
- ---- Parser.java
- ---- Writer.java

- **resources**/
- -- dump/ => base of infos needed for trojan
- ---- data.set.sh
- -- infos/ => clean and well parsed needed informations for trojan
- ---- os.json
- -- javadoc/
- ---- tar/ => tar file to get javadoc
- ------ JTrojan.javadoc.tar
- -- lib/ => external dependences
- ---- gson-2.8.0.jar
- ---- commons-logging-1.2.jar
- ---- httpclient-4.5.3.jar
- ---- httpcore-4.4.7.jar
- ---- json-20140107.jar
- -- bin/ => other scripts to help me
- ---- make.javadoc.sh
- ---- open.javadoc.sh
- ---- clear.javadoc.sh