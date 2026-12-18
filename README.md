<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-trees">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# js-trees

[![CI](https://github.com/hexlet-components/js-trees/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/js-trees/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/js-trees/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/js-trees/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=js-trees), образовательного проекта.

## Зачем это нужно

Деревья на изменяемых узлах: узел знает своих детей и родителя, и его можно менять на месте. Нужна курсам, где разбирают обход дерева и рекурсию.

Парная к ней библиотека
[@hexlet/immutable-fs-trees](https://github.com/hexlet-components/js-immutable-fs-trees)
решает ту же задачу неизменяемыми структурами: сравнение двух подходов и есть предмет изучения.

## Install

```sh
npm install @hexlet/trees
```

## Usage example

```javascript
import Tree from '@hexlet/trees';

const tree = new Tree('/', 'root directory');
tree.getMeta(); // 'root directory'
const etcNode = tree.addChild('etc');
etcNode.getKey(); // 'etc'

tree.hasChild('etc'); // true
etcNode.getParent() === tree; // true

etcNode.hasChildren(); // false
tree.hasChildren(); // true

const libNode = etcNode.addChild('lib');
libNode === tree.getChild('lib'); // true
libNode === tree.getDeepChild(['etc', 'lib']); // true

etcNode.removeChild('lib'); // true
etcNode.hasChild('lib'); // false
```

For more information, see the [Full Documentation](https://github.com/hexlet-components/js-trees/tree/master/docs)
