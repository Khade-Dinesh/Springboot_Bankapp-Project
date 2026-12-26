pipeline{
    agent {label 'Run-Server'}
    stages{
        stage("Clone stage"){
            steps{
                echo "clone stage"
                git url: "https://github.com/Khade-Dinesh/Springboot_Bankapp-Project.git", branch: "master"
            }
        }
        stage("Stage build and Test"){
            steps{
                echo "build and test stage"
                sh "docker build -t goldencat-app ."
            }
        }
        stage("Deploy stage"){
            steps{
                echo "deploy stage"
                sh "docker compose down && docker compose up -d --build"
            }
        }
    }
}
