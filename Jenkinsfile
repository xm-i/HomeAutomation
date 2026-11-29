properties([
  disableConcurrentBuilds(),
  pipelineTriggers([githubPush()])
])

node {
  try{
    stage('CheckOut'){
      checkout([$class: 'GitSCM', branches: [[name: '*/master']], doGenerateSubmoduleConfigurations: false, extensions: [[$class: 'SubmoduleOption', disableSubmodules: false, parentCredentials: false, recursiveSubmodules: true, reference: '', trackingSubmodules: false]], submoduleCfg: [], userRemoteConfigs: [[url: 'https://github.com/xm-i/HomeAutomation']]])
    }

    stage('Configuration'){
      configFileProvider([configFile(fileId: 'e9c00749-507b-44ed-8279-697fff8e451d', targetLocation: 'HomeAutomation/appsettings.json')]) {}
    }

    stage('Build HomeAutomation'){
      dotnetBuild configuration: 'Release', project: 'HomeAutomation.sln', sdk: '.NET10', unstableIfWarnings: true
    }

    withCredentials( \
        bindings: [sshUserPrivateKey( \
          credentialsId: '02c7532f-3df9-4393-bddb-eca365b6fef9', \
          keyFileVariable: 'SSH_KEY')]) {
      stage('Deploy HomeAutomation'){
        sh 'scp -pr -i ${SSH_KEY} ./HomeAutomation/bin/Release/net10.0/* root@home-automation.internal:/opt/home-automation-service'
      }

      stage('Restart HomeAutomation'){
        sh 'ssh -i ${SSH_KEY} root@home-automation.internal service home_automation restart'
      }
    }

    stage('Notify Slack'){
      slackSend(
        color: 'good',
        message: "HomeAutomationサービスのデプロイが完了しました。"
      )
    }
  }catch( Exception e ) {
      slackSend(
        color: 'danger',
        message: "HomeAutomationサービスのデプロイに失敗しました。"
      )
      throw e
  }
}