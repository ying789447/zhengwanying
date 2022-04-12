node {
    def gitUrl = "git@gitee.com:youngfit/easy-springmvc-maven.git"
    def git_Branch = 'master'
    value = "*****************************************************"

    mavenHome = tool "maven3.8.5"
    env.MAVEN_HOME = "${mavenHome}"
    env.PATH = "${mavenHome}/bin:${env.PATH}"

    stage ('拉取代码') {
        print "${value}"
        git branch: "${git_Branch}", url: "${gitUrl}", credentialsId: "111"
    }

    stage ('编译打包') {
        print "${value}"
        sh 'mvn clean package'
    }

    stage ('发布到tomcat-server') {
        print "${value}"
        sh 'scp /root/.jenkins/workspace/test-p2/target/easy-springmvc-maven.war tomcat-server:/root/upload'
    }

    stage ('运行最新服务') {
        print "${value}"
        sh 'ansible tomcat-server -m shell -a "nohup /opt/script/app.sh &"'
    }
}