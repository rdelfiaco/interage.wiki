Criar Maquina Angular
`sudo docker build -f Dockerfile .`

`sudo docker run -p 8080:8080 <id_conteiner>`


Criar Maquina Nodejs
`sudo docker build -f nodejs.Dockerfile .`

`sudo docker run -p 3000:3000 --network host <id_conteiner>`