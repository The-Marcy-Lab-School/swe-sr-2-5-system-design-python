# Short Responses

For this short response assignment, aim to write a response with the following
qualities (your instructor will give you feedback on these areas):

- [ ] Addresses all parts of the prompt
- [ ] Accurately uses relevant technical terminology
- [ ] Is free of grammar and spelling mistakes (double check with Grammarly!)
- [ ] Uses markdown to enhance readability (preview in VS Code with
      Command/Control + Shift + V)
- [ ] Is easy to comprehend

Write your response in the space provided. Make sure to preview your markdown
to check how it is rendered before submitting.

## Question 1

Boro Bikes rents bikes across the borough. Riders pay 25 cents a minute, and receive an invoice after each ride. Mechanics keep the fleet working, and they repair broken bikes first.

A developer has drafted one class for the whole system:

```mermaid
classDiagram
    class BoroBikes {
        -_bikes: list
        +add_bike(serial) None
        +fleet_size() int
        +invoice_total(minutes) float
        +invoice_text(minutes, name) str
        +repair_priority(serial) str
        +rota_for(name, days) str
    }
```

`repair_priority(serial)` returns `'urgent'` for any serial that starts with `BROKEN`, and `'normal'` otherwise.

**Part 1**

List each responsibility `BoroBikes` carries. For each one, name a change Boro Bikes might ask for that would mean editing this class. Then explain what goes wrong when one class has that many reasons to change. Use the term **responsibility** in your response.

**Part 2**

Redraw the design so that each class has one responsibility. You can write the diagram as text in [Mermaid Live](https://mermaid.live) and paste that text here as a code block marked `mermaid`. Give every attribute its type and every method its return type, and label every relationship. Then name any method in your design that needs none of its object's data, and say where it belongs instead. Use the term **module function** in your response.

### Your Response

[Write your response here]

## Question 2

Linden Street Community Garden lends its raised-bed plots to neighbors for the growing season. A plot goes to one gardener at a time, and a gardener can hold at most two plots.

A developer has designed two classes, and each one can hand out a plot:

```mermaid
classDiagram
    class Gardener {
        +name: str
        +plots: list
        +plot_count() int
        +claim(plot) str
    }
    class Plot {
        +number: int
        +assigned: bool
        +assign_to(gardener) str
    }
    Gardener --> Plot : holds up to two
```

- `gardener.claim(plot)` checks that the gardener holds fewer than two plots, but never checks whether the plot is free. It sets `plot.assigned` and adds the plot to `gardener.plots`.
- `plot.assign_to(gardener)` checks that the plot is free, but never checks how many plots the gardener holds. It sets `plot.assigned` and adds the plot to `gardener.plots`.

**Part 1**

Describe one sequence of calls that gives a plot to a second gardener, and one that gives a gardener a third plot. For each, explain why neither class stops it.

**Part 2**

Name the class that should enforce both rules and hand out every plot, and redraw the design with it. Defend that choice by naming the real-world action it mirrors: at a community garden, who actually hands out a plot? Then name one cost of your design compared with the developer's. Use the terms **coordinator** and **creator responsibility** in your response.

### Your Response

[Write your response here]

## Question 3

Linden Street Community Garden lends its raised-bed plots to neighbors for the growing season. The garden records each plot's assignment as an `Assignment` that links one `Gardener` to one `Plot`. Partway through the season, a gardener can hand their plot over to a neighbor. In Version 1, only the assignment knows its gardener, and the garden finds a gardener's plots by searching its one list of assignments:

```py
# Version 1

class Gardener:
    def __init__(self, name):
        self.name = name


class Plot:
    def __init__(self, number):
        self.number = number


class Assignment:
    def __init__(self, gardener, plot):
        self.gardener = gardener
        self.plot = plot


class Garden:
    def __init__(self):
        self._assignments = []

    def assign(self, gardener, plot):
        assignment = Assignment(gardener, plot)
        self._assignments.append(assignment)
        return assignment

    def plots_for(self, gardener):
        return [assignment.plot.number for assignment in self._assignments
                if assignment.gardener == gardener]

    def hand_over(self, assignment, neighbor):
        assignment.gardener = neighbor


garden = Garden()
ana = Gardener('Ana')
ben = Gardener('Ben')
plot_4 = garden.assign(ana, Plot(4))

garden.hand_over(plot_4, ben)

print(plot_4.gardener.name)
print(garden.plots_for(ana))
print(garden.plots_for(ben))
```

In Version 2, each gardener also keeps a list of their own assignments, so a gardener's page can show `ana.assignments` without asking the garden. `Gardener` and `Garden.assign()` change, and the last three lines print from the gardeners' own lists. Everything else is the same as Version 1:

```py
# Version 2

class Gardener:
    def __init__(self, name):
        self.name = name
        self.assignments = []


    def assign(self, gardener, plot):
        assignment = Assignment(gardener, plot)
        self._assignments.append(assignment)
        gardener.assignments.append(assignment)
        return assignment


print(plot_4.gardener.name)
print(len(ana.assignments))
print(len(ben.assignments))
```

**Part 1**

Predict what Version 1 prints. Explain why `plots_for()` gives the right answer for both gardeners after the hand-over, and name the question that `plot_4.gardener` answers in one step and the question the garden answers by searching. Use the term **one-way reference** in your response.

**Part 2**

Predict what Version 2 prints, and explain why Ana's and Ben's lists disagree with `plot_4.gardener`. Then say which class you would make responsible for keeping the two sides in step, and what `hand_over()` would have to change. Use the term **bidirectional reference** in your response.

### Your Response

[Write your response here]
