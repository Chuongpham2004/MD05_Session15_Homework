pipeline {
    agent any
    stages {
        stage('Validate Config') {
            // Chạy promtool trong image Prometheus (cần plugin Docker Pipeline)
            agent {
                docker {
                    image 'prom/prometheus:v3.5.0'
                    args '--entrypoint='
                    reuseNode true
                }
            }
            steps {
                dir('prometheus') {
                    // Cấu hình sai -> promtool trả mã lỗi -> pipeline FAILED,
                    // các stage phía sau (Deploy) bị bỏ qua
                    sh 'promtool check config prometheus.yml'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker restart prometheus'
            }
        }
    }
}
