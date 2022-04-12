node {
    def gitUrl = "git@gitee.com:youngfit/easy-springmvc-maven.git"
    def git_Branch = 'master'
    value = "=========================================================="
    mavenHome = tool "maven3.8.5"
    env.MAVEN_HOME = "${mavenHome}"
    env.PATH = "${mavenHome}/bin:${env.PATH}"
    
    stage ('编译打包') {
        print "${value}"
        sh 'mvn -v'
    }
    
}