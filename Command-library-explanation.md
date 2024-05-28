
### Command Syntax:

- **`--omit=<sections>`**: Omit specific sections from the output.
  - Sections: `time`, `memory`, `system_info`, `additional_info`
  - Example: `--omit=memory,system_info`

- **`--iterations=<number>`**: Specify the number of iterations for the hash rate test.
  - Example: `--iterations=100000`

### Examples:

1. **Default Behavior:**
   ```sh
   python script.py
   ```
   - Runs the script with 420,000 iterations and includes all sections in the output. 420,000 was a specific variable number found to b run best on native linux/android devices 

2. **Specify Iterations:**
   ```sh
   python script.py --iterations=100000
   ```
   - Runs the script with 100,000 iterations instead of the default 420,000. All sections are included in the output.

3. **Omit Memory Section:**
   ```sh
   python script.py --omit=memory
   ```
   - Runs the script with the default 420,000 iterations but omits the memory usage information from the output.

4. **Omit Multiple Sections:**
   ```sh
   python script.py --omit=memory,system_info
   ```
   - Runs the script with the default 420,000 iterations and omits both the memory usage and system information sections from the output.

5. **Specify Iterations and Omit Sections:**
   ```sh
   python script.py --iterations=500000 --omit=memory,additional_info
   ```
   - Runs the script with 500,000 iterations and omits the memory usage and additional information sections from the output.

6. **Omit All Optional Sections:**
   ```sh
   python script.py --omit=time,memory,system_info,additional_info
   ```
   - Runs the script with the default 420,000 iterations but only includes the essential output. All other sections are omitted.

### Detailed Explanations:

1. **Default Behavior:**
   ```sh
   python script.py
   ```
   - This runs the script with the default settings. It performs 420,000 iterations of hash simulations and prints all the information sections, including time, memory usage, system information, and additional information.

2. **Specify Iterations:**
   ```sh
   python script.py --iterations=100000
   ```
   - Here, we specify that the script should perform 100,000 iterations instead of the default 420,000. This is useful if you want to run a shorter or longer test.

3. **Omit Memory Section:**
   ```sh
   python script.py --omit=memory
   ```
   - In this command, we are telling the script to run with the default number of iterations but to skip printing the memory usage information. This can be useful if you are only interested in other metrics.

4. **Omit Multiple Sections:**
   ```sh
   python script.py --omit=memory,system_info
   ```
   - This command runs the script with the default number of iterations and omits both the memory usage and system information sections from the output. This allows you to focus on the remaining sections.

5. **Specify Iterations and Omit Sections:**
   ```sh
   python script.py --iterations=500000 --omit=memory,additional_info
   ```
   - Here, we specify 500,000 iterations for the test and omit the memory usage and additional information sections. This is useful if you want a more customized output that focuses on specific data.

6. **Omit All Optional Sections:**
   ```sh
   python script.py --omit=time,memory,system_info,additional_info
   ```
   - This command runs the script with the default 420,000 iterations but only prints the essential output. All optional sections (time, memory, system info, and additional info) are omitted. This results in a minimalistic output.

### Notes:

- **Combining Commands:** You can mix and match the commands to fit your needs. The order of the commands doesn't matter.
- **Omission Logic:** By default, all sections are included unless specifically omitted using the `--omit` command.

So there you go, Morty. Now you have a flexible, command-driven script that lets you customize what information you want to see. Get out there and start hashing!