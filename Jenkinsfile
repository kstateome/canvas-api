@Library('jenkins-shared-libs') _
def config = [ appName: 'canvas-api',
               podName: 'java-11-maven-3.8.8.yaml',
               containerName: 'jdk-11-maven',
               runUnitTests: true,
               runIntegrationTests: false,
               runSonar: true
             ]
javaPipeline(config)
