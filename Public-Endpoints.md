## Introduction
This page describes the public endpoints of the OpenConext Engine and their uses.

## Engine Proxy IdP Metadata
Endpoint: __/authentication/idp/metadata__

This endpoint specifies the OpenConext Engine IdP metadata. This metadata can be used by Service Providers (SPs) that want to use the Engine as their Identity Provider (IdP). 

Endpoint: __/authentication/idp/metadata?sp-entity-id=https%3A%2F%2Fmysp.com%2FassertionConsume__

This endpoint gives you the same metadata. Specify the Entity ID of the SP in the query parameter 'sp-entity-id'. This endpoint is necessary if an SP uses an URL to refresh the Engine metadata.  If an alternative signing certificate for the Engine is configured, this new certificate will be published in the metadata.  Users will then be able to log into the SP after the SP has refreshed the metadata.

## Engine Proxy SP Metadata
Endpoint: __/authentication/sp/metadata__
This endpoint specifies the Engine SP Metadata. Hence, this is metadata for IdPs, to add the Engine as your registered SP.

## Engine Registered IdP's Metadata

Endpoint: __/authentication/proxy/idps-metadata__

Metadata with ALL known Engine IdPs.

Endpoint: __/authentication/proxy/idps-metadata?sp-entity-id=https%3A%2F%2Fmysp.com%2FassertionConsume__

This endpoint gives you all known Engine IdP's for the SP you have configured.  It only provides the IdP's this SP has permission to connect to.  Furthermore, it gives the metadata for SP with the endpoint: 'https://mysp.com/assertionConsume' (Shibboleth expects to see itself in the metadata document).

Finally, if an alternative signing certificate is configured in the Engine, the new public key will be published in the metadata.