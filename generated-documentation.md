# Otc-Auth Manual

OTC-Auth Command Line Interface for managing OTC clouds

```text
otc-auth [command] [global flags] [command flags]
```

### Global Flags

```text
      --alsologtostderr                   log to standard error as well as files
      --log_backtrace_at traceLocations   when logging hits line file:N, emit a stack trace
      --log_dir string                    If non-empty, write log files in this directory
      --log_link string                   If non-empty, add symbolic links in this directory to the log files
      --logbuflevel int                   Buffer log messages logged at this level or lower (-1 means don't buffer; 0 means buffer INFO only; ...). Has limited applicability on non-prod platforms.
      --logtostderr                       log to standard error instead of files
      --skip-tls-verification             Skip TLS Verification. This is insecure. Either provide this argument or set the environment variable SKIP_TLS_VERIFICATION
      --stderrthreshold severityFlag      logs at or above this threshold go to stderr (default 2)
  -v, --v Level                           log level for V logs
      --vmodule vModuleFlag               comma-separated list of pattern=N settings for file-filtered logging
```

### Commands

* [otc-auth access-token](#otc-auth-access-token)
* [otc-auth access-token create](#otc-auth-access-token-create)
* [otc-auth access-token delete](#otc-auth-access-token-delete)
* [otc-auth access-token help](#otc-auth-access-token-help)
* [otc-auth access-token list](#otc-auth-access-token-list)
* [otc-auth cce](#otc-auth-cce)
* [otc-auth cce check-kube-certs](#otc-auth-cce-check-kube-certs)
* [otc-auth cce get-kube-config](#otc-auth-cce-get-kube-config)
* [otc-auth cce help](#otc-auth-cce-help)
* [otc-auth cce list](#otc-auth-cce-list)
* [otc-auth completion](#otc-auth-completion)
* [otc-auth documentation](#otc-auth-documentation)
* [otc-auth help](#otc-auth-help)
* [otc-auth login](#otc-auth-login)
* [otc-auth login help](#otc-auth-login-help)
* [otc-auth login iam](#otc-auth-login-iam)
* [otc-auth login idp-oidc](#otc-auth-login-idp-oidc)
* [otc-auth login idp-saml](#otc-auth-login-idp-saml)
* [otc-auth login remove](#otc-auth-login-remove)
* [otc-auth openstack](#otc-auth-openstack)
* [otc-auth openstack config-create](#otc-auth-openstack-config-create)
* [otc-auth openstack help](#otc-auth-openstack-help)
* [otc-auth projects](#otc-auth-projects)
* [otc-auth projects help](#otc-auth-projects-help)
* [otc-auth projects list](#otc-auth-projects-list)
* [otc-auth temp-access-token](#otc-auth-temp-access-token)
* [otc-auth temp-access-token create](#otc-auth-temp-access-token-create)
* [otc-auth temp-access-token help](#otc-auth-temp-access-token-help)

# Commands

## `otc-auth access-token`

Manage AK/SK

```text
otc-auth access-token [flags]
```

### Command Flags

```text
  -h, --help                    help for access-token
  -d, --os-domain-name string   OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
```

## `otc-auth access-token create`

Create new AK/SK

```text
otc-auth access-token create [flags]
```

### Command Flags

```text
  -s, --description string   Description of the token (default "Token by otc-auth")
  -h, --help                 help for create
  -o, --output               Output contents of what would be written to ak-sk-env.sh to stdout instead
```

## `otc-auth access-token delete`

Delete existing AK/SKs

```text
otc-auth access-token delete [flags]
```

### Command Flags

```text
  -h, --help           help for delete
  -t, --token string   The AK/SK token to delete
```

## `otc-auth access-token help`

Help about any command

```text
otc-auth access-token help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth access-token list`

List existing AK/SKs

```text
otc-auth access-token list [flags]
```

### Command Flags

```text
  -h, --help   help for list
```

## `otc-auth cce`

Manage Cloud Container Engine

```text
otc-auth cce [flags]
```

### Command Flags

```text
  -h, --help                     help for cce
  -d, --os-domain-name string    OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
  -p, --os-project-name string   Name of the project you want to access. Either provide this argument or set the environment variable OS_PROJECT_NAME
```

## `otc-auth cce check-kube-certs`

Reads KubeConfig and warns when malformed or expired certificates are found.
This does NOT check to make sure certs are correctly signed or that the hostnames are correct for your usecase.

```text
otc-auth cce check-kube-certs [flags]
```

### Command Flags

```text
  -h, --help   help for check-kube-certs
```

## `otc-auth cce get-kube-config`

Get remote kube config and merge it with existing local config file

```text
otc-auth cce get-kube-config [flags]
```

### Command Flags

```text
  -a, --alias string             Setting this changes the naming scheme for clusters in the Kube Config from {project name}/{cluster name} to the alias set
  -c, --cluster string           Name of the clusterArg you want to access. Either provide this argument or set the environment variable CLUSTER_NAME
      --days-valid int           Period (in days) that the config will be valid (default 7)
  -h, --help                     help for get-kube-config
  -o, --output                   Output fetched kube config to stdout instead of merging it with your existing kube config
  -s, --server string            Override the server attribute in the kube config with the specified value
      --skip-kube-tls            Setting this adds the insecure-skip-tls-verify rule to the config for every cluster
  -l, --target-location string   Where the kube config should be saved (default "~/.kube/config")
```

## `otc-auth cce help`

Help about any command

```text
otc-auth cce help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth cce list`

Lists Project Clusters in CCE

```text
otc-auth cce list [flags]
```

### Command Flags

```text
  -h, --help   help for list
```

## `otc-auth completion`

To load completions:

Bash:

    $ source <(otc-auth completion bash)

    # To load completions for each session, execute once:
    # Linux:
    $ otc-auth completion bash > /etc/bash_completion.d/otc-auth
    # macOS:
    $ otc-auth completion bash > $(brew --prefix)/etc/bash_completion.d/otc-auth

Zsh:

    # If shell completion is not already enabled in your environment,
    # you will need to enable it.  You can execute the following once:

    $ echo "autoload -U compinit; compinit" >> ~/.zshrc

    # To load completions for each session, execute once:
    $ otc-auth completion zsh > "${fpath[1]}/_otc-auth"

    # You will need to start a new shell for this setup to take effect.

fish:

    $ otc-auth completion fish | source

    # To load completions for each session, execute once:
    $ otc-auth completion fish > ~/.config/fish/completions/otc-auth.fish

PowerShell:

    PS> otc-auth completion powershell | Out-String | Invoke-Expression

    # To load completions for every new session, run:
    PS> otc-auth completion powershell > otc-auth.ps1
    # and source this file from your PowerShell profile.


```text
otc-auth completion [bash|zsh|fish|powershell]
```

### Command Flags

```text
  -h, --help   help for completion
```

## `otc-auth documentation`

Generates markdown documentation

```text
otc-auth documentation [flags]
```

### Command Flags

```text
  -h, --help   help for documentation
```

## `otc-auth help`

Help about any command

```text
otc-auth help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth login`

Login to the Open Telekom Cloud and receive an unscoped token

```text
otc-auth login [flags]
```

### Command Flags

```text
  -h, --help   help for login
```

## `otc-auth login help`

Help about any command

```text
otc-auth login help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth login iam`

Login to the Open Telekom Cloud through its Identity and Access Management system and receive an unscoped token

```text
otc-auth login iam [flags]
```

### Command Flags

```text
  -h, --help                       help for iam
  -d, --os-domain-name string      OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
  -p, --os-password string         Password for the OTC IAM system. Either provide this argument or set the environment variable OS_PASSWORD
      --os-user-domain-id string   User Id number, can be obtained on the "My Credentials page" on the OTC. Required if --totp is provided.  Either provide this argument or set the environment variable OS_USER_DOMAIN_ID
  -u, --os-username string         Username for the OTC IAM system. Either provide this argument or set the environment variable OS_USERNAME
  -o, --overwrite-token            Overrides .otc-info file
  -r, --region string              OTC region code. Either provide this argument or set the environment variable REGION
  -t, --totp string                6-digit time-based one-time password (TOTP) used for the MFA login flow. Needs to be used in conjunction with the os-user-domain-id flag or the OS_USER_DOMAIN_ID environment variable
```

## `otc-auth login idp-oidc`

Login to the Open Telekom Cloud through an Identity Provider and OIDC and receive an unscoped token

```text
otc-auth login idp-oidc [flags]
```

### Command Flags

```text
  -c, --client-id string        Client ID as set on the IdP. Either provide this argument or set the environment variable CLIENT_ID
  -s, --client-secret string    Secret ID as set on the IdP. Either provide this argument or set the environment variable CLIENT_SECRET
  -h, --help                    help for idp-oidc
  -i, --idp-name string         Required for authentication with IdP
      --idp-url string          Required for authentication with IdP
      --oidc-scopes strings     Flag to set the scopes which are expected from the OIDC request. Either provide this argument or set the environment variable OIDC_SCOPES (default [openid])
  -d, --os-domain-name string   OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
  -o, --overwrite-token         Overrides .otc-info file
  -r, --region string           OTC region code. Either provide this argument or set the environment variable REGION
      --service-account         Flag to be set when using a service account
```

## `otc-auth login idp-saml`

Login to the Open Telekom Cloud through an Identity Provider and SAML and receive an unscoped token

```text
otc-auth login idp-saml [flags]
```

### Command Flags

```text
  -h, --help                    help for idp-saml
  -i, --idp-name string         Required for authentication with IdP
      --idp-url string          Required for authentication with IdP
  -d, --os-domain-name string   OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
  -p, --os-password string      Password for the OTC IAM system. Either provide this argument or set the environment variable OS_PASSWORD
  -u, --os-username string      Username for the OTC IAM system. Either provide this argument or set the environment variable OS_USERNAME
  -o, --overwrite-token         Overrides .otc-info file
  -r, --region string           OTC region code. Either provide this argument or set the environment variable REGION
```

## `otc-auth login remove`

Removes login information for a cloud

```text
otc-auth login remove [flags]
```

### Command Flags

```text
  -h, --help                    help for remove
  -d, --os-domain-name string   OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
```

## `otc-auth openstack`

Manage Openstack Integration

```text
otc-auth openstack [flags]
```

### Command Flags

```text
  -h, --help   help for openstack
```

## `otc-auth openstack config-create`

Creates new clouds.yaml

```text
otc-auth openstack config-create [flags]
```

### Command Flags

```text
  -l, --config-location string   Where the config should be saved (default "~/.config/openstack/clouds.yaml")
  -h, --help                     help for config-create
```

## `otc-auth openstack help`

Help about any command

```text
otc-auth openstack help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth projects`

Manage Project Information

```text
otc-auth projects [flags]
```

### Command Flags

```text
  -h, --help   help for projects
```

## `otc-auth projects help`

Help about any command

```text
otc-auth projects help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```

## `otc-auth projects list`

List Projects in Active Cloud

```text
otc-auth projects list [flags]
```

### Command Flags

```text
  -h, --help   help for list
```

## `otc-auth temp-access-token`

Manage AK/SK

```text
otc-auth temp-access-token [flags]
```

### Command Flags

```text
  -h, --help                    help for temp-access-token
  -d, --os-domain-name string   OTC domain name. Either provide this argument or set the environment variable OS_DOMAIN_NAME
```

## `otc-auth temp-access-token create`

Manage temporary AK/SK

```text
otc-auth temp-access-token create [flags]
```

### Command Flags

```text
  -t, --duration-seconds int   The token's lifetime, in seconds. Valid times are between 900 and 86400 seconds (default 900)
  -h, --help                   help for create
  -o, --output                 Output contents of what would be written to ak-sk-env.sh to stdout instead
```

## `otc-auth temp-access-token help`

Help about any command

```text
otc-auth temp-access-token help [command] [flags]
```

### Command Flags

```text
  -h, --help   help for help
```
