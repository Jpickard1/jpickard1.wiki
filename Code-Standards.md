# Research Software Development Philosophy

I strive to create **readable, reusable, and maintainable research software**. I believe in **documentation-driven development** and **lean coding principles**, where a clear focus on research objectives drives every stage of development.

<blockquote style="text-align: right;">
"Any fool can write code that a computer can understand.<br>
Good programmers write code that humans can understand."<br>
                                    — <em>Martin Fowler</em>
</blockquote>

Effective software standards are built on meaningful conventions. The best code follows rules that emphasize clarity and structure, helping both developers and users understand and contribute to the project. Like language, these conventions should evolve over time and adapt to different teams or projects.

While my specific style may vary between projects, I aim to follow these core principles and guidelines:


### Key Principles

To ensure my software is robust and user-friendly, I adhere to the following principles:

1. **Comprehensive Documentation for Users and Developers**  
   Clear, thorough documentation allows users to install and use the software and for developers to understand, fix, and contribute with ease.

2. **Consistent Coding Standards**  
   Consistency in code style and structure promotes readability and helps developers navigate and build upon existing codebases.

3. **Change Logs & Version Control**  
   Maintaining a well-documented change log and using version control ensures traceable development, helping both users and contributors track progress and updates.

4. **Prototyping**  
   Many projects are proof-of-concept prototypes or experimental algorithms that demonstrate new ideas rather than provide stable, maintainable software. These projects require similar clarity but should not *necessarily* be overly engineered for maintainability or robustness that are required of tools.

### Favorite Resources

The following resources guide my development practices and uphold the quality of my software projects:

- **[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)**  
  A standardized `git` commit style that improves readability in version histories (i.e. the `git log`).

- **[PEP 8: Python Style Guide](https://peps.python.org/pep-0008/)**  
  A foundation of `Python` code standards, ensuring a readable and consistent coding style.

- **[Sphinx: Automatic Documentation Generation](https://www.writethedocs.org/guide/tools/sphinx/)**
  A tool for automatically generating documentation from well structured, commented code.

## Additional Resources

### Naming Conventions

- ‘n<var>’ number or size of ‘bar’
- ‘i<var>’ counter or index of the other element in ‘var’

### Quick References

- **[Matlab Style Guide Cheat Sheet](https://drive.google.com/file/d/1zq1TdUfhmnglk0In5zAE5_r3d-ziVagY/view?usp=sharing)**: A one page style guide for writing in MATLAB

- **Git Cheat Sheets**: [V1](https://training.github.com/downloads/github-git-cheat-sheet.pdf), [V2](https://education.github.com/git-cheat-sheet-education.pdf)

### Books

- **[SCRUM](https://drive.google.com/file/d/1fqmNmZxQrbhgBRp3fPgMyFtryAai5aMo/view?usp=sharing)** by Jeff Sutherland  
  Although uncommon for research software & teams, scrum offers a structured approach to collaboration, clear priorities, and iterative progress — a practice I highly value and try to use.

- **[Clean Code A Handbook of Agile Software Craftsmanship](https://drive.google.com/file/d/1fB1jvhj6wrw80uwEbqxgBR0NCUXXct7G/view?usp=sharing)** by Robert C. Martin and friends

### Other

- **[Diataxis](https://diataxis.fr/)**  
    A technical documentation writing guide

- **[Minimizing Software Complexity](https://www.youtube.com/watch?app=desktop&v=d6PG6xdoU4c)**:  
<blockquote style="text-align: right;">
    Code complexity is inversely related to the number of indentations required.
</blockquote>

- Refactoring:
<blockquote style="text-align: right;">
    Leave the campground cleaner than you found it
</blockquote>

- Avoid passing Boolean arguments.

- [List of emojis for GitHub commit messages](https://gist.github.com/georgekrax/dfeb283f714c722ca28b4e98ada29d1c)

--- 

This approach enables me to develop software that not only meets research needs but is also accessible and easy for others to extend and maintain.
