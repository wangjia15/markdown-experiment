# script.js 文件分析

## 文件概述
这是一个功能完整的 TodoList（待办事项）应用的 JavaScript 代码，采用面向对象编程的方式实现。

## 完整代码

```javascript
// TodoList 应用主脚本
class TodoApp {
    constructor() {
        this.todos = [];
        this.currentFilter = 'all';
        this.editingTodoId = null;
        this.deletingTodoId = null;

        this.init();
    }

    // 初始化应用
    init() {
        this.loadTodos();
        this.bindEvents();
        this.render();
        this.updateCounts();
    }

    // 绑定事件监听器
    bindEvents() {
        // 添加待办事项
        const addBtn = document.getElementById('addBtn');
        const todoInput = document.getElementById('todoInput');

        addBtn.addEventListener('click', () => this.addTodo());
        todoInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') this.addTodo();
        });

        // 筛选按钮
        const filterBtns = document.querySelectorAll('.filter-btn');
        filterBtns.forEach(btn => {
            btn.addEventListener('click', (e) => {
                this.setFilter(e.target.dataset.filter);
            });
        });

        // 清除已完成
        document.getElementById('clearCompleted').addEventListener('click', () => {
            this.clearCompleted();
        });

        // 导出数据
        document.getElementById('exportBtn').addEventListener('click', () => {
            this.exportData();
        });

        // 编辑模态框
        document.getElementById('closeModal').addEventListener('click', () => {
            this.closeEditModal();
        });

        document.getElementById('cancelEdit').addEventListener('click', () => {
            this.closeEditModal();
        });

        document.getElementById('saveEdit').addEventListener('click', () => {
            this.saveEdit();
        });

        // 删除确认模态框
        document.getElementById('cancelDelete').addEventListener('click', () => {
            this.closeDeleteModal();
        });

        document.getElementById('confirmDelete').addEventListener('click', () => {
            this.confirmDelete();
        });

        // 点击模态框外部关闭
        document.getElementById('editModal').addEventListener('click', (e) => {
            if (e.target.id === 'editModal') {
                this.closeEditModal();
            }
        });

        document.getElementById('confirmModal').addEventListener('click', (e) => {
            if (e.target.id === 'confirmModal') {
                this.closeDeleteModal();
            }
        });

        // 编辑输入框回车保存
        document.getElementById('editInput').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') this.saveEdit();
        });
    }

    // 生成唯一ID
    generateId() {
        return Date.now().toString(36) + Math.random().toString(36).substr(2);
    }

    // 添加待办事项
    addTodo() {
        const input = document.getElementById('todoInput');
        const prioritySelect = document.getElementById('prioritySelect');
        const dueDateInput = document.getElementById('dueDateInput');

        const text = input.value.trim();
        if (!text) {
            this.showMessage('请输入待办事项内容', 'warning');
            return;
        }

        const todo = {
            id: this.generateId(),
            text: text,
            completed: false,
            priority: prioritySelect.value,
            dueDate: dueDateInput.value,
            createdAt: new Date().toISOString()
        };

        this.todos.unshift(todo);
        this.saveTodos();
        this.render();
        this.updateCounts();

        // 清空输入
        input.value = '';
        dueDateInput.value = '';
        prioritySelect.value = 'medium';

        this.showMessage('待办事项添加成功', 'success');
    }

    // 切换完成状态
    toggleTodo(id) {
        const todo = this.todos.find(t => t.id === id);
        if (todo) {
            todo.completed = !todo.completed;
            this.saveTodos();
            this.render();
            this.updateCounts();
        }
    }

    // 打开编辑模态框
    openEditModal(id) {
        const todo = this.todos.find(t => t.id === id);
        if (!todo) return;

        this.editingTodoId = id;

        const modal = document.getElementById('editModal');
        const editInput = document.getElementById('editInput');
        const editPriority = document.getElementById('editPriority');
        const editDueDate = document.getElementById('editDueDate');

        editInput.value = todo.text;
        editPriority.value = todo.priority;
        editDueDate.value = todo.dueDate;

        modal.classList.add('show');
        editInput.focus();
    }

    // 关闭编辑模态框
    closeEditModal() {
        const modal = document.getElementById('editModal');
        modal.classList.remove('show');
        this.editingTodoId = null;
    }

    // 保存编辑
    saveEdit() {
        if (!this.editingTodoId) return;

        const editInput = document.getElementById('editInput');
        const editPriority = document.getElementById('editPriority');
        const editDueDate = document.getElementById('editDueDate');

        const text = editInput.value.trim();
        if (!text) {
            this.showMessage('待办事项内容不能为空', 'warning');
            return;
        }

        const todo = this.todos.find(t => t.id === this.editingTodoId);
        if (todo) {
            todo.text = text;
            todo.priority = editPriority.value;
            todo.dueDate = editDueDate.value;

            this.saveTodos();
            this.render();
            this.closeEditModal();
            this.showMessage('待办事项更新成功', 'success');
        }
    }

    // 打开删除确认模态框
    openDeleteModal(id) {
        this.deletingTodoId = id;
        const modal = document.getElementById('confirmModal');
        modal.classList.add('show');
    }

    // 关闭删除确认模态框
    closeDeleteModal() {
        const modal = document.getElementById('confirmModal');
        modal.classList.remove('show');
        this.deletingTodoId = null;
    }

    // 确认删除
    confirmDelete() {
        if (!this.deletingTodoId) return;

        this.todos = this.todos.filter(t => t.id !== this.deletingTodoId);
        this.saveTodos();
        this.render();
        this.updateCounts();
        this.closeDeleteModal();
        this.showMessage('待办事项删除成功', 'success');
    }

    // 设置筛选器
    setFilter(filter) {
        this.currentFilter = filter;

        // 更新按钮状态
        document.querySelectorAll('.filter-btn').forEach(btn => {
            btn.classList.remove('active');
        });
        document.querySelector(`[data-filter="${filter}"]`).classList.add('active');

        this.render();
    }

    // 获取筛选后的待办事项
    getFilteredTodos() {
        switch (this.currentFilter) {
            case 'active':
                return this.todos.filter(t => !t.completed);
            case 'completed':
                return this.todos.filter(t => t.completed);
            default:
                return this.todos;
        }
    }

    // 清除已完成的待办事项
    clearCompleted() {
        const completedCount = this.todos.filter(t => t.completed).length;
        if (completedCount === 0) {
            this.showMessage('没有已完成的待办事项', 'info');
            return;
        }

        if (confirm(`确定要清除 ${completedCount} 个已完成的待办事项吗？`)) {
            this.todos = this.todos.filter(t => !t.completed);
            this.saveTodos();
            this.render();
            this.updateCounts();
            this.showMessage(`已清除 ${completedCount} 个待办事项`, 'success');
        }
    }

    // 导出数据
    exportData() {
        if (this.todos.length === 0) {
            this.showMessage('没有数据可以导出', 'info');
            return;
        }

        const dataStr = JSON.stringify(this.todos, null, 2);
        const dataBlob = new Blob([dataStr], { type: 'application/json' });
        const url = URL.createObjectURL(dataBlob);

        const link = document.createElement('a');
        link.href = url;
        link.download = `todolist_${new Date().toISOString().split('T')[0]}.json`;
        link.click();

        URL.revokeObjectURL(url);
        this.showMessage('数据导出成功', 'success');
    }

    // 格式化日期
    formatDate(dateStr) {
        if (!dateStr) return '';

        const date = new Date(dateStr);
        const today = new Date();
        const tomorrow = new Date(today);
        tomorrow.setDate(tomorrow.getDate() + 1);

        if (date.toDateString() === today.toDateString()) {
            return '今天';
        } else if (date.toDateString() === tomorrow.toDateString()) {
            return '明天';
        } else {
            return date.toLocaleDateString('zh-CN', {
                month: 'short',
                day: 'numeric'
            });
        }
    }

    // 检查是否过期
    isOverdue(dateStr) {
        if (!dateStr) return false;

        const date = new Date(dateStr);
        const today = new Date();
        today.setHours(0, 0, 0, 0);

        return date < today;
    }

    // 获取优先级文本
    getPriorityText(priority) {
        const map = {
            'high': '高',
            'medium': '中',
            'low': '低'
        };
        return map[priority] || '中';
    }

    // 渲染待办事项列表
    render() {
        const todoList = document.getElementById('todoList');
        const emptyState = document.getElementById('emptyState');
        const filteredTodos = this.getFilteredTodos();

        if (filteredTodos.length === 0) {
            todoList.style.display = 'none';
            emptyState.style.display = 'block';
            return;
        }

        todoList.style.display = 'block';
        emptyState.style.display = 'none';

        todoList.innerHTML = filteredTodos.map(todo => {
            const isOverdue = this.isOverdue(todo.dueDate) && !todo.completed;
            const dueDateText = this.formatDate(todo.dueDate);

            return `
                <li class="todo-item ${todo.completed ? 'completed' : ''}" data-id="${todo.id}">
                    <input
                        type="checkbox"
                        class="todo-checkbox"
                        ${todo.completed ? 'checked' : ''}
                        onchange="app.toggleTodo('${todo.id}')"
                    >
                    <div class="todo-content">
                        <div class="todo-text">${this.escapeHtml(todo.text)}</div>
                        <div class="todo-meta">
                            <span class="priority-badge priority-${todo.priority}">
                                ${this.getPriorityText(todo.priority)}优先级
                            </span>
                            ${todo.dueDate ? `
                                <span class="due-date ${isOverdue ? 'overdue' : ''}">
                                    📅 ${dueDateText}
                                    ${isOverdue ? ' (已过期)' : ''}
                                </span>
                            ` : ''}
                        </div>
                    </div>
                    <div class="todo-actions">
                        <button class="action-btn edit-btn" onclick="app.openEditModal('${todo.id}')" title="编辑">
                            ✏️
                        </button>
                        <button class="action-btn delete-btn" onclick="app.openDeleteModal('${todo.id}')" title="删除">
                            🗑️
                        </button>
                    </div>
                </li>
            `;
        }).join('');
    }

    // 更新计数
    updateCounts() {
        const allCount = this.todos.length;
        const activeCount = this.todos.filter(t => !t.completed).length;
        const completedCount = this.todos.filter(t => t.completed).length;

        document.getElementById('allCount').textContent = allCount;
        document.getElementById('activeCount').textContent = activeCount;
        document.getElementById('completedCount').textContent = completedCount;
    }

    // HTML转义
    escapeHtml(text) {
        const div = document.createElement('div');
        div.textContent = text;
        return div.innerHTML;
    }

    // 显示消息提示
    showMessage(message, type = 'info') {
        // 创建消息元素
        const messageEl = document.createElement('div');
        messageEl.className = `message message-${type}`;
        messageEl.textContent = message;

        // 添加样式
        Object.assign(messageEl.style, {
            position: 'fixed',
            top: '20px',
            right: '20px',
            padding: '12px 20px',
            borderRadius: '8px',
            color: 'white',
            fontWeight: '500',
            zIndex: '2000',
            maxWidth: '300px',
            wordBreak: 'break-word',
            boxShadow: '0 4px 12px rgba(0, 0, 0, 0.15)',
            animation: 'slideInRight 0.3s ease'
        });

        // 设置背景色
        const colors = {
            success: '#52c41a',
            warning: '#faad14',
            error: '#f5222d',
            info: '#1890ff'
        };
        messageEl.style.background = colors[type] || colors.info;

        // 添加到页面
        document.body.appendChild(messageEl);

        // 3秒后自动移除
        setTimeout(() => {
            messageEl.style.animation = 'slideOutRight 0.3s ease';
            setTimeout(() => {
                if (messageEl.parentNode) {
                    messageEl.parentNode.removeChild(messageEl);
                }
            }, 300);
        }, 3000);
    }

    // 保存到本地存储
    saveTodos() {
        localStorage.setItem('todos', JSON.stringify(this.todos));
    }

    // 从本地存储加载
    loadTodos() {
        const stored = localStorage.getItem('todos');
        if (stored) {
            try {
                this.todos = JSON.parse(stored);
            } catch (e) {
                console.error('加载数据失败:', e);
                this.todos = [];
            }
        }
    }
}

// 添加动画样式
const style = document.createElement('style');
style.textContent = `
    @keyframes slideInRight {
        from {
            opacity: 0;
            transform: translateX(100px);
        }
        to {
            opacity: 1;
            transform: translateX(0);
        }
    }

    @keyframes slideOutRight {
        from {
            opacity: 1;
            transform: translateX(0);
        }
        to {
            opacity: 0;
            transform: translateX(100px);
        }
    }
`;
document.head.appendChild(style);

// 初始化应用
const app = new TodoApp();
```

## 功能分析

### 核心功能

1. **待办事项管理**
   - 添加待办事项（支持优先级、截止日期）
   - 编辑待办事项
   - 删除待办事项（带确认）
   - 标记完成/未完成

2. **筛选功能**
   - 全部、未完成、已完成筛选
   - 批量清除已完成项目

3. **数据功能**
   - localStorage 本地存储
   - JSON 格式数据导出

4. **用户界面**
   - 实时计数显示
   - 消息提示系统
   - 空状态提示

5. **日期管理**
   - 智能日期显示（今天、明天）
   - 过期任务标识

### 技术特点

- **ES6 类语法**：面向对象编程
- **事件驱动**：大量事件监听器
- **数据与视图分离**：集中状态管理
- **安全性**：HTML转义防止XSS
- **用户体验**：键盘快捷键、动画效果

这是一个功能完善、代码结构清晰的现代 JavaScript Todo 应用。