### Hey there <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="25px">

I maintain [TechDep (Technology Dependency Atlas)](https://techdep.org/), an open database of ownership, investment and supply relationships in digital technology. Each record links to its source.

[Explore the database](https://techdep.org/database) · [Methodology](https://techdep.org/methodology) · [Research data on Zenodo](https://doi.org/10.5281/zenodo.25400119) · [GitHub releases](https://github.com/aregvarda/techdep-data/releases)


```swift

import Foundation

struct Profile: CustomStringConvertible {
    
    let name = "Areg Vardanian"
    
    var description: String {
        """
        \(name)\n
        I am an iOS developer.
        Working on teams with project managers, developers, 
        and designers, I have built mobile applications and 
        SDKs focused on excellent user experience and design.
        I am looking to work in a collaborative environment 
        where I can develop products that improve people's lives.\n
        """
    }
    
    enum Skill: String, CaseIterable {
        case swift, uIKit, swiftUI
        case testing, git
        case creativity, tolerance, effectiveness
    }
    
    func proficient(in skills: [Skill] = Skill.allCases) -> String {
        skills
            .map(\.rawValue)
            .map(\.capitalized)
            .map { "- " + $0 + "\n" }
            .reduce("Skills: \n", +)
    }
}

// Paste into a playground!
let profile = Profile()
print(profile.description)
print(profile.proficient())

```
