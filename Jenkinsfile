node {
    def gitUrl = "git@gitee.com:youngfit/easy-springmvc-maven.git"
    def git_Branch = 'master'
    value = "=========================================================="
    stage ('拉取代码') {
        print "${value}"
        git branch: "${git_Branch}", url: "${gitUrl}", credentialsId: "250"
    }
    
    stage ('编译打包') {
        print "${value}"
        sh 'mvn clean package'
    }
     
    stage ('发布运行') {
        print "${value}"
        sh 'ansible-playbook /etc/ansible/scp_war.yaml'
	sh 'ansible tomcat1 -m shell -a "nohup /opt/script/app-jenkins.sh &"'
    }
}
