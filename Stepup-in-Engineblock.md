OpenConext Stepup is integrated in Engineblock. This means that any SP connected to Engineblock can be protected with a second factor.

# Configuration of Engineblock

You need a working installation of OpenConext Stepup. Engineblock will call the "SFO" endpoint of Stepup Gateway.

In your ansible environment:
* Add Stepup GW's public key in `files/certs/stepup_gateway.pem`.
* Configure the following in group vars:
```
engine_stepup_gateway_sfo_entity_id: "https://gateway.yourdomain/second-factor-only/metadata"
engine_stepup_gateway_sfo_sso_location: "https://gateway.yourdomain/second-factor-only/single-sign-on"
engine_stepup_gateway_sfo_public_key_file: "/etc/openconext/stepup_gateway.pem"

engine_stepup_gateway_loa2: "http://yourdomain/assurance/sfo-level2"
engine_stepup_gateway_loa3: "http://yourdomain/assurance/sfo-level3"

engine_stepup_authn_context_class_ref_blacklist_regex: "#http://yourdomain/assurance/loa[1-3]#"
```

# How does it work

For the SP in principle nothing changes. All the handling is done by Engineblock.

In Manage one configures that for a given SP, or an IdP/SP-combination, stepup is required.

After the authnrequest authentication first proceeds normally via the IdP. On return to engine there's the checks for the mandatory attributes, scope and PDP. Then, but before consent, it is checked whether stepup is required for this SP. If so, the user will be sent to the Stepup Gateway to present his or her second factor. If this succeeds or fails, the user is sent back to Engineblock.

If it succeeeded, the user (possibly after giving consent) is sent on on the SP. For the SP there's no difference compared to the no-stepup-scenario, except that in the assertion the AuthnContextClassRef is set to which Level of Assurance has been used.

If engine receives a message from Stepup Gateway that logging in failed, engine will present an error message to the user and logging in is stopped.

# Configuration in Manage

Stepup for a complete SP can be configured in Manage by setting the option coin:stepup:requireloa. Choose the desired minimum LOA. That's all. It can be disabled again by removing the option from the SP.

It is also possible to only require stepup for specific IdP's that login to a given SP. This happens under the IdP in the tab "Stepup". Choose an SP and set the minimum LoA. There's is no combination possible between configuration for the entire SP and also specific for an IdP, as this would be too confusing.

There's also the option coin:stepup:allow_no_token. This is only for the specific usecase where you'd want a user to present a second factor token if they have registered one, but be able to continue to the SP if they don't. The SP will be informed that the user has authenticated at loa1 in the latter case.
