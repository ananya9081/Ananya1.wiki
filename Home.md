Welcome to the Ananya1 wiki!
<html>
<head>

<style type='text/css'>
.embeddedServiceHelpButton .helpButton .uiButton { background-color: #005290; font-family: "Salesforce Sans", sans-serif; }
.embeddedServiceHelpButton .helpButton .uiButton:focus { outline: 1px solid #005290; }
@font-face {
font-family: 'Salesforce Sans';
src: url('https://www.sfdcstatic.com/system/shared/common/assets/fonts/SalesforceSans/SalesforceSans-Regular.woff') format('woff'),
url('https://www.sfdcstatic.com/system/shared/common/assets/fonts/SalesforceSans/SalesforceSans-Regular.ttf') format('truetype');
}
</style>

</head>
<body>
Hello Snap Ins- 
<script type='text/javascript' src='https://service.force.com/embeddedservice/3.0/esw.min.js'></script>
<script type='text/javascript'>
var initESW = function(gslbBaseURL) {
embedded_svc.settings.displayHelpButton = true; //Or false
embedded_svc.settings.language = ''; //For example, enter 'en' or 'en-US'
//embedded_svc.settings.defaultMinimizedText = '...'; //(Defaults to Chat with an Expert)
//embedded_svc.settings.disabledMinimizedText = '...'; //(Defaults to Agent Offline)
//embedded_svc.settings.loadingText = ''; //(Defaults to Loading)
//embedded_svc.settings.storageDomain = 'yourdomain.com'; //(Sets the domain for your deployment so that visitors can navigate subdomains during a chat session)
// Settings for Live Agent
embedded_svc.settings.avatarImgURL = 'https://s3.amazonaws.com/AltiumEcosys1-1/ALU_Apps/avatars/small/avatar_06.png';
embedded_svc.settings.prechatBackgroundImgURL = 'http://www.bigdatasummitcanada.com/wp-content/uploads/2017/09/Manulife_logo.png';
embedded_svc.settings.waitingStateBackgroundImgURL = 'https://www.markes.com/Images/salesforce-chat/waiting.png';
embedded_svc.settings.smallCompanyLogoImgURL = '';

embedded_svc.settings.enabledFeatures = ['LiveAgent'];
embedded_svc.settings.entryFeature = 'LiveAgent';

embedded_svc.init('https://nirmallyapoc-dev-ed.my.salesforce.com', 'https://nirmallyapoc-developer-edition.ap2.force.com/ChatBot', gslbBaseURL, '00D28000001qN1t', 'Live_Agent_Snap_IN', { baseLiveAgentContentURL: 'https://c.la1-c2-ukb.salesforceliveagent.com/content', deploymentId: '57228000000GtrN', buttonId: '57328000000L69t', baseLiveAgentURL: 'https://d.la1-c2-ukb.salesforceliveagent.com/chat', eswLiveAgentDevName: 'EmbeddedServiceLiveAgent_Parent04I28000000PAv2EAG_15f291067e7'}); };

if (!window.embedded_svc) { 
	var s = document.createElement('script'); 
	s.setAttribute('src', 'https://nirmallyapoc-dev-ed.my.salesforce.com/embeddedservice/3.0/esw.min.js'); s.onload = function() { initESW(null); }; 
	document.body.appendChild(s); 
} 
else { 
	initESW('https://nirmallyapoc-dev-ed.my.salesforce.com'); 
}

</script>

</body>
</html>