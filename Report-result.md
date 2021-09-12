
* ***
* {
*   reportName: 'Security group report',
*   total: 10,
*   groups: 'launch-wizard-2,rke,launch-wizard-1,prod-dev-1,product-01-prod,k3s1,testServer,default,gitlab,MiniWeb',
*   hasOpenRule: 4,
*   hasOpenLimitPort: 7,
*   hasOpenRuleGroups: [
*     { groupName: 'launch-wizard-1', openRules: '22-22-tcp-0.0.0.0/0' },
*     {
*       groupName: 'product-01-prod',
*       openRules: '25-25-tcp-0.0.0.0/0,-1--1-icmp-0.0.0.0/0'
*     },
*     {
*       groupName: 'testServer',
*       openRules: '9006-9006-tcp-0.0.0.0/0,8888-8888-tcp-0.0.0.0/0,21-21-tcp-0.0.0.0/0,9006-9006-udp-0.0.0.0/0'
*     },
*     { groupName: 'gitlab', openRules: '1194-1194-udp-0.0.0.0/0' }
*   ],
*   hasOpenLimitPortGroups: [
*     {
*       groupName: 'launch-wizard-2',
*       openRules: '0-65535-tcp,27017-27017-tcp'
*     },
*     { groupName: 'launch-wizard-1', openRules: '22-22-tcp' },
*     {
*       groupName: 'prod-dev-1',
*       openRules: '22-22-tcp,27017-27017-tcp'
*     },
*     { groupName: 'product-01-prod', openRules: '0-65535-tcp' },
*     {
*       groupName: 'testServer',
*       openRules: '0-65535-tcp,22-22-tcp,27017-27017-tcp,3389-3389-tcp'
*     },
*     { groupName: 'gitlab', openRules: '22-22-tcp' },
*     { groupName: 'MiniWeb', openRules: '0-65535-tcp,22-22-tcp' }
*   ]
* }
* {
*   reportName: 'Ec2 report',
*   total: 17,
*   instancesByType: [ { 't2.micro': 8 }, { 't2.small': 7 }, { 't2.medium': 2 } ],
*   instancesByPlatform: [ { windows: 1 }, { linux: 16 } ],
*   instances: [
*     {
*       KeyName: 'windowsServer',
*       InstanceId: 'i-002f131108d45d554',
*       Platform: 'windows',
*       InstanceType: 't2.micro',
*       Name: 'win-emslogger'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0e73dde29df91d411',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'redmine'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-098cda39f1142f232',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'lab-01'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-06de0dc4c9d184b73',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'lab-02'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0883363fcfc408763',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'myAccount-web'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0fef4685cde031a25',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'dev-01'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-071bb509a902c9f60',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'gitlab'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-04333c3877b080238',
*       Platform: 'linux',
*       InstanceType: 't2.medium',
*       Name: 'dev-02'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0d45ff2cc49fb51ca',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'dev-04'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0f3a021b6fa7156b0',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'agent'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0837d38be063eb498',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'sandbox'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-04f958ceee4723666',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'dev-05'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-0f192eac139f11fd4',
*       Platform: 'linux',
*       InstanceType: 't2.small',
*       Name: 'dev-06'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-02b92f512a571f19b',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'dev-07-mongo'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-00bc7be38c8d087e6',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'dev-08-api'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-09962025dd9a89844',
*       Platform: 'linux',
*       InstanceType: 't2.medium',
*       Name: 'dev-09-api'
*     },
*     {
*       KeyName: 'myAccountLinux',
*       InstanceId: 'i-02637b560bbe080a3',
*       Platform: 'linux',
*       InstanceType: 't2.micro',
*       Name: 'dev-10-mongo'
*     }
*   ]
* }
* {
*   reportName: 'User group report',
*   totalUser: 15,
*   users: 'dev,accountance,dev-gitlab-backup,k3s-admin,prod-dev-product-01-online,prod-singapore-product-01-online,prod-asia-36-product-01-online,s3-asia,s3-asia-06,s3-prod-dev-1,SfApi,asia-36,adminCLI,adminnt@myAccount.vn,trnadmin',
*   totalGroup: 7,
*   groups: 'admin,develop,docker,ec2-access,finance,k3s,test',
*   userDetailList: [
*     {
*       UserName: 'dev',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 'AmazonS3FullAccess,s3-dev'
*     },
*     {
*       UserName: 'accountance',
*       UserPolicyList: '',
*       GroupList: 'finance',
*       AttachedManagedPolicies: 'Billing,IAMUserChangePassword'
*     },
*     {
*       UserName: 'dev-gitlab-backup',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 'dev-gitlab-backup'
*     },
*     {
*       UserName: 'k3s-admin',
*       UserPolicyList: '',
*       GroupList: 'k3s',
*       AttachedManagedPolicies: ''
*     },
*     {
*       UserName: 'prod-dev-product-01-online',
*       UserPolicyList: 's3',
*       GroupList: '',
*       AttachedManagedPolicies: ''
*     },
*     {
*       UserName: 'prod-singapore-product-01-online',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-prod-singapore-product-01-online'
*     },
*     {
*       UserName: 'prod-asia-36-product-01-online',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-prod-asia-36-product-01-online'
*     },
*     {
*       UserName: 's3-asia',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-asia'
*     },
*     {
*       UserName: 's3-asia-06',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-asia-06'
*     },
*     {
*       UserName: 's3-prod-dev-1',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-prod-dev-1'
*     },
*     {
*       UserName: 'SfApi',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 'SfExecuteApi'
*     },
*     {
*       UserName: 'asia-36',
*       UserPolicyList: '',
*       GroupList: '',
*       AttachedManagedPolicies: 's3-asia-36'
*     },
*     {
*       UserName: 'adminCLI',
*       UserPolicyList: '',
*       GroupList: 'admin',
*       AttachedManagedPolicies: ''
*     },
*     {
*       UserName: 'adminnt@myAccount.vn',
*       UserPolicyList: '',
*       GroupList: 'admin,develop,finance,ec2-access',
*       AttachedManagedPolicies: ''
*     },
*     {
*       UserName: 'admin01',
*       UserPolicyList: '',
*       GroupList: 'admin,docker',
*       AttachedManagedPolicies: 'test'
*     }
*   ],
*   groupDetailList: [
*     {
*       GroupName: 'admin',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'AdministratorAccess'
*     },
*     {
*       GroupName: 'develop',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'dev,AWSLambdaFullAccess,s3-asia-06,AmazonDynamoDBFullAccess,AmazonS3ReadOnlyAccess,AWSElasticBeanstalkFullAccess,dev-serverless,AmazonSNSFullAccess'
*     },
*     {
*       GroupName: 'docker',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'AmazonEC2ContainerRegistryFullAccess,AmazonEC2ContainerRegistryReadOnly,AmazonElasticContainerRegistryPublicReadOnly,AWSGlueSchemaRegistryReadonlyAccess,AmazonElasticContainerRegistryPublicFullAccess,AWSGlueSchemaRegistryFullAccess,AWSServiceCatalogAppRegistryReadOnlyAccess,AWSServiceCatalogAppRegistryFullAccess,aws-ebs-csi-driver'
*     },
*     {
*       GroupName: 'ec2-access',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'AWSMarketplaceFullAccess,AmazonEC2FullAccess,AmazonRoute53DomainsFullAccess,AmazonRoute53FullAccess'
*     },
*     {
*       GroupName: 'finance',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'Billing'
*     },
*     {
*       GroupName: 'k3s',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: 'aws-ebs-csi-driver'
*     },
*     {
*       GroupName: 'test',
*       GroupPolicyList: '',
*       AttachedManagedPolicies: ''
*     }
*   ]
* }ƒ
