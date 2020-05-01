# Corrections des bugs

Deux bugs étaient présents, l'un empêchait l'ajout d'une tâche et l'autre n'attribuait pas d'ID unique.

## addItem() - Controller.js 

C'est une faute de frappe qui empêchait l'utilisateur d'ajouter une tâche, ce bug bloquait donc toute l'application.
En effet la méthode se nommait _add**d**Item()_ au lieu de _addItem()_.

Avant la correction : 

	Controller.prototype.adddItem = function (title) {
		var self = this;

		if (title.trim() === '') {
			return;
		}

		self.model.create(title, function () {
			self.view.render('clearNewTodo');
			self._filter(true);
		});
	};

Après la correction :

    Controller.prototype.addItem = function (title) {

        var self = this;
        if (title.trim() === '') {
            return;
        }

        self.model.create(title, function () {
            self.view.render('clearNewTodo');
            self._filter(true);
        });
    };

## save() - store.js

La créations des ID pouvait provoquer un bug car la façon de les générer ne les rendait pas unique.

J'ai donc modifier la fonction afin qu'ils soit toujours unique en prenant le nombre de milisecondes depuis 1970 **(Date.now())**

Avant la correction :

    var newId = ""; 
    // Assign an ID
    updateData.id = parseInt(newId);

Apres la correction :

    Store.prototype.save = function (updateData, callback, id) {
        var data = JSON.parse(localStorage[this._dbName]);
        var todos = data.todos;

        callback = callback || function () { };

        // If an ID was actually given, find the item and update each property
        if (id) {
            for (var i = 0; i < todos.length; i++) {
                if (todos[i].id === id) {
                    for (var key in updateData) {
                        todos[i][key] = updateData[key];
                    }
                    break;
                }
            }

            localStorage[this._dbName] = JSON.stringify(data);
            callback.call(this, todos);
        } else {

            // Assign an ID
            updateData.id = Date.now();


            todos.push(updateData);
            localStorage[this._dbName] = JSON.stringify(data);
            callback.call(this, [updateData]);
        }
    };

# Refactoring du code

Certaines portions de code n'était pas optimisé, en effet j'ai éfféctué quelque changement qui améliorent la qualité du code.

## if else if
### Bind() - View.js

Cette méthode utilisait de nombreux **if else if**, j'ai donc modifier cela par un **switch**.
 
La maintenabilité, la lisibilité du code se voie simplifiée, et la performance améliorée.

Avant l'amélioration : 

	View.prototype.bind = function (event, handler) {
		var self = this;
		if (event === 'newTodo') {
			$on(self.$newTodo, 'change', function () {
				handler(self.$newTodo.value);
			});

		} else if (event === 'removeCompleted') {
			$on(self.$clearCompleted, 'click', function () {
				handler();
			});

		} else if (event === 'toggleAll') {
			$on(self.$toggleAll, 'click', function () {
				handler({completed: this.checked});
			});

		} else if (event === 'itemEdit') {
			$delegate(self.$todoList, 'li label', 'dblclick', function () {
				handler({id: self._itemId(this)});
			});

		} else if (event === 'itemRemove') {
			$delegate(self.$todoList, '.destroy', 'click', function () {
				handler({id: self._itemId(this)});
			});

		} else if (event === 'itemToggle') {
			$delegate(self.$todoList, '.toggle', 'click', function () {
				handler({
					id: self._itemId(this),
					completed: this.checked
				});
			});

		} else if (event === 'itemEditDone') {
			self._bindItemEditDone(handler);

		} else if (event === 'itemEditCancel') {
			self._bindItemEditCancel(handler);
		}
	};

Après l'amélioration : 

    View.prototype.bind = function (event, handler) {
        var self = this;
        // amélioration
        switch (event) {
            case 'newTodo':
                $on(self.$newTodo, 'change', function() {
                    handler(self.$newTodo.value);
                });
                break;
            case 'removeCompleted':
                $on(self.$clearCompleted, 'click', function() {
                    handler();
                });
                break;
            case 'toggleAll':
                $on(self.$toggleAll, 'click', function() {
                    handler({ completed: this.checked });
                });
                break;
            case 'itemEdit':
                $delegate(self.$todoList, 'li label', 'dblclick', function() {
                    handler({ id: self._itemId(this) });
                });
                break;
            case 'itemRemove':
                $delegate(self.$todoList, '.destroy', 'click', function() {
                    handler({ id: self._itemId(this) });
                });
                break;
            case 'itemToggle':
                $delegate(self.$todoList, '.toggle', 'click', function() {
                    handler({
                        id: self._itemId(this),
                        completed: this.checked,
                    });
                });
                break;
            case 'itemEditDone':
                self._bindItemEditDone(handler);
                break;
            case 'itemEditCancel':
                self._bindItemEditCancel(handler);
                break;
        }
    };

## Supprésion des messages dans la console de déboggage

Plusieurs fonctions **console.log()** étaient présentent dans le code, la consigne du projet nous demandaient de les supprimer, j'ai donc supprimer toutes les fonctions **console.log()**.

L'affichage de messages dans la console donnait lieu à une boucle inutile dans la fonction : 

### removeItem() - Controller.js

J'ai donc supprimer la boucle : 

    Controller.prototype.removeItem = function (id) {
        var self = this;
        var items;
        self.model.read(function (data) {
            items = data;
        });

        //  --- SUPPRIMER
        items.forEach(function (item) {
            if (item.id === id) {
                console.log("Element with ID: " + id + " has been removed.");
            }
        });
        // ----

        self.model.remove(id, function () {
            self.view.render('removeItem', id);
        });

        self._filter();
    };