# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?
- How does file permission protect confidentiality?

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?
- Why do security systems use hashing?


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```

**Questions**
- Why is system uptime important?
- What happens if a system is unavailable?

## Deliverables
Include:
- Screenshot of file permissions
- <img width="1920" height="1200" alt="20261127_113621_grim" src="https://github.com/user-attachments/assets/46807ea1-cb41-4850-9bce-3f9bf92af8af" />

- Screenshot of hash results
- <img width="1920" height="1200" alt="20261127_113622_grim" src="https://github.com/user-attachments/assets/f5719c12-d1ea-4729-ba28-c2630ebae522" />

- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.
