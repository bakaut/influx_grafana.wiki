bluemix.net

#bx api https://api.eu-gb.bluemix.net
#bx plugin install container-registry -r Bluemix
#bx login -u fifo.mail@gmail.com -p Password -c 47f33e3038e5ac9a5d53669f87e3c8ab  -o bakaut -s dev

#bx cr login
#bx cr namespace-add bakaut

bx cs locations
bx cs cluster-create --location lon02  --name arduino
bx cs clusters

bx cs workers arduino