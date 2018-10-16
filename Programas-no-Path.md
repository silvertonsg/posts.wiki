
# Adicionar programas no PATH

Recentemente precisei instalar java (jdk) no Ubuntu 12.04. Preferi baixar o instalavel no site da oracle e colocar na maquina, mas fazendo isso, o java não é adicionado no path, ou seja, não conseguia compliar uma classe via terminal.  
Como usa o update-alterantives para alterar entre vesões, decidi colocar o java que baixei no update-alteranatives para poder alternar entre as versões do java 1.6 e 1.7.
Para adicionar o java no update-alternatives, execute o seguinte comando no console:

```
sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.6.0_41/bin/java 40
```
A parte “sudo update-alternatives –install /usr/bin/java java” e padrão.  
A parte “/usr/lib/jvm/jdk1.6.0_41/” é o caminho onde seu java esta, no meu caso ,coloquei nesta pasta, a proxima parte “/bin/java 40″ é padrão.  
Se fizer o mesmo com um pacote baixo do java 1.7, quando executar o comando:

```
Selection Path Priority Status
------------------------------------------------------------
0 /usr/lib/jvm/jdk1.7.0_15/bin/java 40 auto mode
* 1 /usr/lib/jvm/jdk1.6.0_41/bin/java 1 manual mode
2 /usr/lib/jvm/jdk1.7.0_15/bin/java 40 manual mode
 
Press enter to keep the current choice[*], or type selection number:
```
Agora, é só selecionar a versão do java que deseja usar e boa sorte.  
Para teste, fiz a mesma coisa com um pacote do maven:
```
sudo update-alternatives --install /usr/bin/mvn mvn /opt/apache-maven-3.0.5/bin/mvn 1
```

Após isso, no terminal, quando executo mvn, ele executa o maven.
