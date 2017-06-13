Le principe des templates de Django est de reconnaître trois types d'instructions :

- Les variables : avec le motif {{ mavariable }};
- Les tags : avec le motif {% montag %} ou bien le motif {% montag %}...{% endmontag %};
- Les filtres qu'on peut adjoindre aux variables en utilisant le caractère |;
- Pour finir il faut savoir que les motifs {{, }}, {%, %}, {# et #} sont réservés, vous ne pouvez pas les utiliser pour autre choses.