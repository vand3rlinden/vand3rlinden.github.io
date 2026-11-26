---
title: 'Exchange Online: Reject Direct Send'
date: 2025-08-07T15:03:37+02:00
draft: false
categories: ["email"]
cover: 
  image: /images/exo-reject-direct-send/exo-reject-direct-send-front.png
---

> _In this post, you will learn what Direct Send is, how attackers can abuse it, and how to block its use with Reject Direct Send._

## What is Direct Send?
Direct Send is a method used to send email directly to Exchange Online hosted mailboxes from on-premises devices, applications, or third-party cloud services, using your own accepted domain(s) in Exchange Online over your MX endpoint. Only the P1 `MailFrom` (envelope sender) is evaluated, the P2 `From` header is not checked.

Many organizations do not need Direct Send at all, which turns it into an unnecessary path for bad actors to spoof your own accepted domains. Even when SPF, DKIM, and DMARC are properly configured, there are situations where a spoofed email can still be delivered to internal mailboxes when Direct Send is allowed. For example:
- When SPF validation fails, the email can still be accepted if the [implicit email authentication](https://vand3rlinden.com/post/mdo-handling-false-positives-false-negatives/#how-inbound-email-works-in-microsoft-365) passes. This mechanism goes beyond traditional authentication methods by using additional signals to determine the final verdict for inbound messages.
- If additional protections, such as **Spoof Intelligence** and the **Honor DMARC policy** settings (if a message is detected as Spoof by Spoof Intelligence) are not enabled in your anti-phishing policy.

## What does Reject Direct Send do?
When enabled, Reject Direct Send blocks messages that are sent anonymously from an address in one of your accepted domains.

Rejected messages receive the following response:

```
550 5.7.68 TenantInboundAttribution; Direct Send not allowed for this organization from unauthorized sources
```

## Before you enable Reject Direct Send as an existing tenant
Direct Send traffic may include third-party services that you have authorized to use your domain, or email applications hosted on-premises. To make sure these legitimate messages are not rejected once Reject Direct Send is enabled, they must be attributed to a connector:

1. **Identify legitimate senders**: Review the Direct Send (DRS) scenario in the **Change Optics Report** in the Exchange admin center (**Reports** > **Mail flow** > **Change Optics Report**). The SPF records of your accepted domains are another good starting point, since every sender that is allowed to send on behalf of your domain should already be documented there.

2. **Create a partner inbound connector** for each legitimate sender, matching either the TLS certificate used to send the messages (recommended) or the source IP addresses. You can follow the guidance in the following Microsoft Learn articles:
   - [Configure a TLS certificate-based connector for SMTP relay (recommended)](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365#configure-a-tls-certificate-based-connector-for-smtp-relay)
   - [Configure an IP address-based connector for SMTP relay](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365#configure-an-ip-address-based-connector-for-smtp-relay)

3. **Validate the connector attribution** for each partner by checking the message trace details of a message they sent:

```
Get-MessageTraceV2 -MessageId "<message ID>" | Get-MessageTraceDetailV2 | Format-List
```

> **Known issue**: Messages forwarded by third-party services that do not use Sender Rewriting Scheme (SRS) will fail SPF when they return to your tenant. With Reject Direct Send enabled and no partner connector in place, these messages will be rejected.

## Alternative: send authenticated email with an OAuth application
A partner connector is the right fix for third-party services and on-premises mail servers. For your own applications, scripts and devices, it is often better to stop sending anonymous email altogether and **authenticate** instead. Microsoft recommends Modern authentication (OAuth) over Basic authentication, and Basic authentication for SMTP AUTH (client submission) in Exchange Online is being retired. You can authenticate an Entra ID app registration in two ways:

- **Microsoft Graph API (recommended for applications)**: Use the [sendMail](https://learn.microsoft.com/en-us/graph/api/user-sendmail) API with the `Mail.Send` application permission. The message is sent from a mailbox in your tenant, which means it is authenticated and never shows up as Direct Send traffic.
- **SMTP AUTH with OAuth**: If the application or device can only speak SMTP but supports OAuth, use client SMTP submission (`smtp.office365.com`, port 587) with the `SMTP.SendAsApp` permission. See [Authenticate an IMAP, POP, or SMTP connection using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth).

> **Least privilege**: By default, the `Mail.Send` application permission allows the app to send email as **any** user in your tenant. Scope the app to only the mailbox(es) it needs with [RBAC for Applications in Exchange Online](https://learn.microsoft.com/en-us/exchange/permissions-exo/application-rbac), which replaces the legacy Application Access Policies. Also prefer a certificate over a client secret for the app credentials.

If your device or application cannot authenticate with OAuth at all, Microsoft points to alternatives such as [High Volume Email](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/high-volume-mails-m365) (internal recipients only), [Azure Communication Services Email](https://learn.microsoft.com/en-us/azure/communication-services/concepts/email/email-smtp-overview) (internal and external recipients), or SMTP relay with a partner connector as described above.

## How to enable Reject Direct Send
For existing tenants, Reject Direct Send is opt-in and disabled by default. For new tenants, Microsoft is rolling out Reject Direct Send **enabled by default**, without the option to disable it.

To enable it, you need the **Organization Configuration** role:

1. Connect to Exchange Online PowerShell: `Connect-ExchangeOnline`
2. Enable Reject Direct Send: `Set-OrganizationConfig -RejectDirectSend $true`
3. Validate the status: `Get-OrganizationConfig | Format-List RejectDirectSend`

The change can take up to 30 minutes to propagate. If needed, you can roll back the change to allow Direct Send again: `Set-OrganizationConfig -RejectDirectSend $false`

## How an adversary can abuse DirectSend for Phishing
For this test, I have set up a new demo tenant with the following configuration:

- **Anti-phishing policy**: 
  - Spoof Intelligence enabled
  - Honor DMARC policy enabled (If the message is detected as `SPOOF` and DMARC Policy is set as `p=reject`)
- **Applied action**: If a message is detected as spoofed by Spoof Intelligence > Quarantine the message
- **Quarantine policy**: DefaultFullAccessWithNotificationPolicy
- **RejectDirectSend**: `$false`
- The domain of the victum is not DMARC-compliant (`p=none`)

### DirectSend Allowed (default for existing tenants)
In this scenario, an attacker attempts to phish a user in the demo tenant by trying sending an email directly to the inbox from a malicious server, where port 25 is open for outbound traffic. The attacker follows these steps:

1. The attacker first obtains the MX record of the target domain. They notice that the MX record points to Microsoft 365. Since they cannot tell whether DirectSend is enabled, they decide to attempt delivery.

2. Using the **outdated** `Send-MailMessage` cmdlet, the attacker sends a malicious attachment to the target. This is done with the following PowerShell script:

```
$PSEmailServer = "yourdomain-com.mail.protection.outlook.com"
$SMTPPort = 25
$MailTo = "adelev@yourdomain.com"
$MailFrom = "Shaggy Rogers <shaggy@yourdomain.com>" #This email address does not require a mailbox, can be any value before the @ symbol
$MailSubject = "Test email"
$MailBody = "Hi Adele, please help me out with this test."
$Attachment = "C:/temp/test.docx"
Send-MailMessage -From $MailFrom -To $MailTo -Attachments $Attachment -Subject $MailSubject -Body $MailBody -Port $SMTPPort -WarningAction "SilentlyContinue"
```

3. The malicious server from the attacker is not authorized to send email for `yourdomain.com`, because its public IP is missing from the SPF record of the victums domain. However, the email may still be accepted based on the implicit email authentication. Fortunately, the receiving tenant has Spoof Intelligence enabled and the email has been detected as `SPOOF` by Spoof Intelligence. As a result, the message is quarantined because of the configured applied action. 

![IMAGE](/images/exo-reject-direct-send/exo-reject-direct-send-1.png)

4. However, this tenant does not have **request to release from quarantine** restrictions enabled for the applied action. This means the user can release the message themselves and open the malicious attachment.

![IMAGE](/images/exo-reject-direct-send/exo-reject-direct-send-2.png)

### Reject DirectSend
For this test, I used the same demo tenant, but this time with RejectDirectSend set to `$true`. The attacker followed the same steps, but now encountered the following error when attempting to send a message:

![IMAGE](/images/exo-reject-direct-send/exo-reject-direct-send-3.png)

## References
- [Microsoft Learn - Direct Send Setup](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365#direct-send-send-mail-directly-from-your-device-or-application-to-microsoft-365-or-office-365)
- [Microsoft Tech Community - Reject Direct Send now Generally Available in Exchange Online](https://techcommunity.microsoft.com/blog/exchange/reject-direct-send-now-generally-available-in-exchange-online/4573787)
- [Microsoft Learn - Authenticate an IMAP, POP, or SMTP connection using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)



