# 使用ansible批量初始化与探测节点

## Context

使用ansible批量初始化与探测节点，手写playbook练习语法格式

## Key Takeaway

- 写完配置文件后优先使用工具检查语法格式
- 有时网络导致的问题多尝试几次就好了

## Practice

```
mlkem768\":true},\"server\":\"35.229.164.243\",\"skip-cert-verify\":false,\"sni\":\"www.blackrock.com\",\"supported\":{\"ShadowRocket\":false,\"Shadowrocket\":false,\"shadowrocket\":false
---
- name: Verify Node
  hosts: all
  gather_facts: false
  tasks:
    - name: Get Node IP
      shell:
        cmd: "curl -s ifconfig.me || curl -s ipinfo.io/ip"
        executable: /bin/bash
      register: nodeip

    - name: Check IP
      shell:
        cmd: "bash <(curl -L https://IP.Check.Place) -4 -y -p"
        executable: /bin/bash
      register: ipreport
      failed_when: ipreport.rc not in [0, 1]

    - name: Check Net
      shell:
        cmd: "bash <(curl -L https://NET.Check.Place) -4 -y -R GD -p"
        executable: /bin/bash
      register: netreport
      failed_when: netreport.rc not in [0, 1]

    - name: Download IpReport To Localhost
      copy:
        content: "{{ ipreport.stdout }}"
        dest: "reports/ipreport-{{ nodeip.stdout }}.txt"
        remote_src: true
      become: false
      delegate_to: localhost

    - name: Download NetReport To Localhost
      copy:
        content: "{{ netreport.stdout }}"
        dest: "reports/netreport-{{ nodeip.stdout }}.txt"
        remote_src: true
      become: false
      delegate_to: localhost
```

## Next Step

巩固知识
