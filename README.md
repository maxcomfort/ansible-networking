# Ansible Networking Examples

This repository contains example Ansible playbooks for Cisco IOS, Cisco NX-OS,
and Palo Alto PAN-OS devices. Clone it, copy the example files, replace the
sample addresses and credentials, and run the playbooks from the platform
directory.

## Requirements

- Ansible Core 2.15 or newer
- Network access to the devices
- SSH access for Cisco devices
- HTTPS API access for Palo Alto devices

Install the collections for the platform you want to use:

```bash
cd cisco
ansible-galaxy collection install -r requirements.yml

cd ../paloalto
ansible-galaxy collection install -r requirements.yml
```

The collection versions in `requirements.yml` are pinned for reproducibility.

## Cisco IOS and NX-OS

1. Create your local inventory:

   ```bash
   cd cisco
   cp inventory.example inventory
   ```

2. Edit `inventory` and replace the documentation addresses with your device
   addresses. The example uses `192.0.2.x`, which is reserved for documentation
   and is not a real device address.

3. Review the connection settings in `group_vars/ios/ios_vars.yml` and
   `group_vars/nxos/nxos_vars.yml`. Change `ansible_user`, connection options,
   and privilege settings as needed.

4. Create local encrypted credential files:

   ```bash
   cp group_vars/ios/ios_vault.yml.example group_vars/ios/ios_vault.yml
   cp group_vars/nxos/nxos_vault.yml.example group_vars/nxos/nxos_vault.yml
   ```

   Edit both files and replace the `change-me` values. Then encrypt them:

   ```bash
   ansible-vault encrypt group_vars/ios/ios_vault.yml
   ansible-vault encrypt group_vars/nxos/nxos_vault.yml
   ```

5. Run either example and enter the vault password when prompted:

   ```bash
   ansible-playbook test_ios.yml --ask-vault-pass
   ansible-playbook test_nxos.yml --ask-vault-pass
   ```

The IOS example writes command output to `device_outputs/`. This directory is
ignored by Git.

## Palo Alto PAN-OS

1. Create your local inventory:

   ```bash
   cd paloalto
   cp inventory.example inventory
   ```

2. Edit `inventory` and replace the documentation address with your firewall
   address.

3. Review `group_vars/paloalto/paloalto_vars.yml`. The example uses the
   `ansible_host` value from your inventory as the API address.

4. Create and encrypt your local credential file:

   ```bash
   cp group_vars/paloalto/paloalto_vault.yml.example \
     group_vars/paloalto/paloalto_vault.yml
   ```

   Edit the copied file, replace `change-me`, and encrypt it:

   ```bash
   ansible-vault encrypt group_vars/paloalto/paloalto_vault.yml
   ```

5. Run the example:

   ```bash
   ansible-playbook test.yml --ask-vault-pass
   ```

## Local secret handling

The following local files are intentionally ignored by Git:

- `inventory` - device addresses and host-specific variables
- `.vpw` - optional vault-password file
- `*_vault.yml` - encrypted credentials
- `ansible.log` - Ansible runtime log
- `device_outputs/` - IOS command output

Use `--ask-vault-pass` as shown above, or create a `.vpw` file and set
`ANSIBLE_VAULT_PASSWORD_FILE=./.vpw` when running a playbook. Never commit a
password file or plaintext credentials.

## Repository layout

```text
cisco/
  inventory.example       Cisco inventory template
  requirements.yml        Cisco collection dependencies
  test_ios.yml            IOS connectivity example
  test_nxos.yml           NX-OS connectivity example
  group_vars/
    ios/                  IOS connection and credential variables
    nxos/                 NX-OS connection and credential variables

paloalto/
  inventory.example       PAN-OS inventory template
  requirements.yml        PAN-OS collection dependencies
  test.yml                PAN-OS API connectivity example
  group_vars/paloalto/    PAN-OS connection and credential variables
```
