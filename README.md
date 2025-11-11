# Operational Security & Anonymity Guide

## Understanding Threat Models

### Define Your Threat Model
- **Identify adversaries**: Corporations, hackers, or specific entities
- **Determine capabilities**: Technical resources and legal authority
- **Assess risks**: What you're protecting and potential consequences
- **Resources**: [EFF's Threat Modeling Guide](https://ssd.eff.org/module/your-security-plan)

## Digital Hygiene Fundamentals

### Communication Security
- **[Signal](https://signal.org/)** for encrypted messaging (verify safety numbers)
- **[ProtonMail](https://proton.me/mail)** or **[Tutanota](https://tutanota.com/)** for encrypted email
- **[Session](https://getsession.org/)** for metadata-resistant messaging
- **Avoid SMS/regular email** for sensitive communications

### Network Anonymity

#### VPN Usage
- **Choose reputable providers**: [Mullvad](https://mullvad.net/), [ProtonVPN](https://protonvpn.com/), [IVPN](https://www.ivpn.net/)
- **No-logs policy** verification required
- **Payment**: Cryptocurrency or cash
- **Kill switch** always enabled
- **DNS leak protection** essential
- **Testing**: [DNS Leak Test](https://www.dnsleaktest.com/)

#### Tor Network
- **[Tor Browser](https://www.torproject.org/)** for web browsing
- **Avoid torrents** over Tor
- **Don't log into personal accounts** while using Tor
- Use **bridges** if Tor is blocked
- **Tor Project Official Site**: https://www.torproject.org/

## Device Security

### Computer Hardening
- **[Qubes OS](https://www.qubes-os.org/)** or **[Tails](https://tails.boum.org/)** for high-security needs
- **Full disk encryption** enabled
- **Regular security updates**
- **Minimal software installation**

### Mobile Security
- **[GrapheneOS](https://grapheneos.org/)** or **[CalyxOS](https://calyxos.org/)** on compatible devices
- **Disable unnecessary sensors**
- **App permissions** minimized
- **No biometric authentication**

## Online Presence Management

### Account Creation
- **Separate identities** for different activities
- **Unique email** for each important account
- **No personal information** in profiles
- **Different usernames** across platforms

### Social Media
- **Assume everything is public**
- **No location tagging**
- **Metadata removal** from images
- **Limited personal details**
- **Tool**: [ExifTool](https://exiftool.org/) for metadata removal

## Financial Privacy

### Payment Methods
- **Cash** for sensitive purchases
- **[Monero](https://www.getmonero.org/)** or **Bitcoin** (with proper mixing)
- **Prepaid cards** purchased with cash
- **No loyalty programs**

### Banking
- **Separate accounts** for different purposes
- **Cash deposits/withdrawals** when possible
- **Credit monitoring** services

## Operational Patterns

### Behavioral Security
- **Consistent patterns** avoid standing out
- **Normal appearance** in public
- **Avoid discussing** sensitive topics electronically
- **Regular security audits**

### Physical Security
- **Device separation** when possible
- **Clean devices** for sensitive activities
- **No sensitive data** on always-carried devices

## Technical Implementation

### Browser Security
```javascript
// Recommended browser settings
- Resist fingerprinting: Enabled
- JavaScript: Disabled when possible
- Cookies: Clear on exit
- Tracking protection: Maximum
```

### Email Security
- **Alias services** ([SimpleLogin](https://simplelogin.io/), [AnonAddy](https://anonaddy.com/))
- **PGP encryption** for sensitive emails
- **Separate email providers** for different identities
- **PGP Guide**: [EFF PGP Tutorial](https://ssd.eff.org/module/how-use-pgp-linux)

## Advanced Techniques

### Network Isolation
- **Public Wi-Fi** with VPN (never direct)
- **Mobile data** preferred over home internet
- **Device dedicated** to specific activities

### Data Protection
- **[Veracrypt](https://www.veracrypt.fr/)** for file encryption
- **Plausible deniability** where appropriate
- **Regular secure deletion** of unnecessary data

## Common Mistakes to Avoid

### OpSec Failures
- **Mixing identities** across platforms
- **Location leaks** through photos or posts
- **Pattern recognition** in behavior
- **Device correlation** through usage

### Technical Errors
- **DNS leaks** from misconfigured VPN
- **Browser fingerprinting** through plugins
- **Metadata exposure** in files
- **Time zone mismatches**

## Maintenance & Monitoring

### Regular Checks
- **Google yourself** to see public information
- **[Have I Been Pwned](https://haveibeenpwned.com/)** for credential breaches
- **Data broker removal** services
- **Credit report monitoring**

### Continuous Learning
- **Stay updated** on new threats
- **Test your security** regularly
- **Adapt techniques** as technology changes

## Legal Considerations

### Know Your Rights
- **Legal encryption use** in your jurisdiction
- **Data protection laws** (GDPR, CCPA)
- **Right to remain silent** where applicable
- **Legal counsel** for specific situations

### Ethical Boundaries
- **Respect others' privacy**
- **Avoid illegal activities**
- **Protect whistleblowers** through legal channels
- **Journalistic integrity** protections

## Tools & Resources

### Recommended Software
- **Password managers**: [Bitwarden](https://bitwarden.com/), [KeePassXC](https://keepassxc.org/)
- **Encrypted storage**: [Cryptomator](https://cryptomator.org/), [Veracrypt](https://www.veracrypt.fr/)
- **Secure notes**: [Standard Notes](https://standardnotes.com/), [Joplin](https://joplinapp.org/)
- **File sharing**: [OnionShare](https://onionshare.org/), [Firefox Send](https://send.firefox.com/)

### Learning Resources
- **[Privacy Guides](https://www.privacyguides.org/)** - Comprehensive privacy recommendations
- **[EFF Surveillance Self-Defense](https://ssd.eff.org/)** - Digital security guides
- **[The New Oil](https://thenewoil.org/)** - Privacy resources and tutorials
- **[Decius's Security Guide](https://github.com/Decius/holistic-security)** - Advanced security practices
- **[Privacy Tools](https://www.privacytools.io/)** - Software recommendations

### Verification & Testing Resources
- **[BrowserLeaks](https://browserleaks.com/)** - Browser fingerprinting tests
- **[IPLeak](https://ipleak.net/)** - IP and DNS leak testing
- **[Cover Your Tracks](https://coveryourtracks.eff.org/)** - Browser fingerprinting test by EFF

### Community Resources
- **[Privacy Reddit](https://www.reddit.com/r/privacy/)** - Privacy discussions
- **[OPsec Reddit](https://www.reddit.com/r/opsec/)** - Operational security discussions
- **[Whonix Forums](https://forums.whonix.org/)** - Anonymity-focused discussions

---

## Important Reminder

**Complete anonymity is extremely difficult to achieve and maintain.** This guide focuses on reducing your digital footprint and increasing privacy, but determined adversaries with significant resources may still be able to track activities. Always operate within legal boundaries and consider the ethical implications of your actions.

### Additional Reading
- [EFF: Why Anonymity Matters](https://www.eff.org/issues/anonymity)
- [Tor Project: Why Use Tor](https://www.torproject.org/about/torusers.html.en)
- [Privacy Guides: Advanced Privacy Tips](https://www.privacyguides.org/en/advanced/)

<p align="center">
	<img src="https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/footers/gray0_ctp_on_line.svg?sanitize=true" />
</p>
