pipeline{
    agent any;
    stages{ 
        stage("code clone"){ 
            steps{ 
                git url: "https://github.com/Krishnavats56/online_shop.git",branch:"Hackathon"
                }
            }
        stage("build"){ 
            steps{ 
                sh "docker build -t shop-app ."
                } 
        }
        stage("push to dockerhub"){ 
            steps{ 
                withCredentials([usernamePassword(
                    credentialsId:"dockerhubcreds",
                    passwordVariable:"dockerhubPass",
                    usernameVariable:"dockerhubUser"
                    )]){ 
                        sh "docker login -u ${env.dockerhubUser} -p ${env.dockerhubPass}" 
                        sh "docker image tag shop-app ${env.dockerhubUser}/shop-app" 
                        sh "docker push ${env.dockerhubUser}/shop-app"
                        }
                        }
                        }
                        stage("deploy"){
                            steps{ 
                                sh "docker compose up -d"
                                }
                                }
                                }
                                }
