# Какая лабораторная в каком файле

Номер в имени отчёта показывает порядок работ в репозитории. Если он расходится с номером недели в презентации, ориентируйся на название задания и слайд.

| Лаба | Где искать задание | Отчёт | Диаграммы и другие файлы |
|---|---|---|---|
| 1. Выбор проекта | [Introduction to SA, слайд 6](../SA_labs/Lab%20Week%201%20%28Introduction%20to%20SA%29.pdf#page=6) | [01-case-study.md](01-case-study.md) | [PROJECT_BRIEF.md](../PROJECT_BRIEF.md) |
| 2. Сбор требований | [Requirements Gathering, слайд 17](../SA_labs/Lab%20Week%202%20%28Requirements%20Gathering.%20Questions%20to%20the%20customer%29.pdf#page=17) | [02-elicitation.md](02-elicitation.md) | |
| 3. Спецификация требований | [List of Requirements, слайд 39](../SA_labs/Lab%20Week%204%20%28List%20of%20Requirements%29.pdf#page=39) | [03-requirements.md](03-requirements.md) | |
| 4. Жизненный цикл и методология | [Choosing a Model and Methodology, слайд 22](../SA_labs/Lab%20Week%205%20%28Choosing%20a%20model%20and%20methodology%29.pdf#page=22) | [04-methodology.md](04-methodology.md) | |
| 5. Use Case UML | [Use Case Diagram, слайд 20](../SA_labs/Lab%20Week%204%20%28Use%20Case%20Diagram%29-26.pdf#page=20), [T8 UML, слайд 21](../SA_labs/T8%20-%20UML.pptx.pdf#page=21) | [05-use-cases.md](05-use-cases.md) | [use-case.puml](../diagrams/use-case.puml) · [SVG](../diagrams/use-case.svg) |
| 6. Sequence UML | [UML Sequence Diagrams, слайд 30](../SA_labs/Lab%20Week%207%20-%20%28UML%20Sequence%20Diagrams%29.pdf#page=30) | [06-sequence.md](06-sequence.md) | [sequence-card-purchase.puml](../diagrams/sequence-card-purchase.puml) · [SVG](../diagrams/sequence-card-purchase.svg) |
| 7. State Chart UML | [State Chart Diagrams, слайд 21](../SA_labs/Lab%20Week%208%20-%20%28State%20Chart%20Diagram%20Diagrams%29.pdf#page=21) | [07-state-charts.md](07-state-charts.md) | [state-order.puml](../diagrams/state-order.puml) · [SVG](../diagrams/state-order.svg)<br>[state-ticket.puml](../diagrams/state-ticket.puml) · [SVG](../diagrams/state-ticket.svg)<br>[state-payment-attempt.puml](../diagrams/state-payment-attempt.puml) · [SVG](../diagrams/state-payment-attempt.svg) |
| 8. System Design | [Introduction to System Design, слайд 37](../SA_labs/Lab%20Week%209%20-%20%28Introduction%20to%20System%20Design%29.pdf#page=37) | [08-system-design.md](08-system-design.md) | [architecture-map.puml](../diagrams/architecture-map.puml) · [SVG](../diagrams/architecture-map.svg)<br>[ADR-001](../architecture/adr/001-modular-monolith.md) и [ADR-002](../architecture/adr/002-inventory-transactions.md) |
| 9. Implementation & Testing | [Implementation & Testing, слайд 11](../SA_labs/Lab%20Week%2010%28Implementation%2CTesting%29-2.pdf#page=11) | [09-implementation-testing.md](09-implementation-testing.md) | |

## Общие файлы

- [class-model.md](class-model.md) описывает классы для лабораторных 6 и 7. Диаграмма доступна в [PlantUML](../diagrams/class-diagram.puml) и [SVG](../diagrams/class-diagram.svg).
- [architecture/README.md](../architecture/README.md) — итоговый архитектурный документ. В нём собраны диаграммы из лабораторных и отдельно показано развёртывание в [deployment.puml](../diagrams/deployment.puml) · [SVG](../diagrams/deployment.svg). [Презентация с требованиями к итоговому документу](../SA_labs/Building%20the%20Final%20Software%20Architecture%20Document.pdf).
- [SA_labs](../SA_labs/) — исходные презентации. Дополнительный вопрос преподаватель задаёт на очной лабораторной. [Правила оценивания, слайд 4](../SA_labs/Lab%20Week%201%20%28Introduction%20to%20SA%29.pdf#page=4).
