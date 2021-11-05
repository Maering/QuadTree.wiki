Welcome to the QuadTree wiki!

```JAVA

/*
 * Taken from https://github.com/Maering/QuadTree
 */

package com.boschung.airport.optimization.poc.service.data.quadtree;

import androidx.annotation.Nullable;

import com.boschung.airport.optimization.poc.utils.collections.FairMap;

import java.util.ArrayList;
import java.util.Collection;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Predicate;

import lombok.EqualsAndHashCode;
import lombok.Getter;
import lombok.NonNull;

public class QuadTree<T extends QuadTree.Item> {

    private final QuadTree.Node<T> mRoot;

    public QuadTree(
            @NonNull final QuadTree.Capacity capacity,
            final float centerX,
            final float centerY,
            final float minWidth,
            final float minHeight
    ) {
        this(capacity, centerX, centerY, minWidth, minHeight, Float.MAX_VALUE, Float.MAX_VALUE);
    }

    public QuadTree(
            @NonNull final QuadTree.Capacity capacity,
            final float centerX,
            final float centerY,
            final float minWidth,
            final float minHeight,
            final float maxWidth,
            final float maxHeight
    ) {
        mRoot = new Node<>(capacity.getCapacity(), centerX, centerY, minWidth, minHeight, maxWidth, maxHeight);
    }

    public final QuadTree.Node<T> getRoot() {
        return mRoot;
    }

    /**
     * Tries to insert an item in this node.
     * If the node is FULL it will be converted from leaf to parent and subsequents nodes will be created.
     * Values from the current node will be transferred to the corresponding subsequent node.
     * Once the transfer is complete, the item will be inserted into the correct sub-node.
     * @param item to insert
     * @return true if operation was successful otherwise false.
     */
    public synchronized boolean insert(@NonNull final T item) {
        final long time = System.nanoTime();
        boolean b =  mRoot.insert(item);
        // System.out.println(String.format("Inserted in QuadTree in %.5f ms", (System.nanoTime() - time) / (1000.0 * 1000.0)));
        return b;
    }

    /**
     * Removes an item from the node.
     * @param item
     * @return
     */
    public synchronized boolean remove(@NonNull final T item) {
        return mRoot.remove(item);
    }

    /* ------------------------------------------------------------------------------- */

    public enum Capacity
    {
        Tiny(16),
        Small(64),
        Medium(256),
        Large(1024),
        Huge(4096),
        Mega(16384);

        private final int mSlots;

        Capacity(final int capacity) {
            mSlots = capacity;
        }

        public final int getCapacity() {
            return mSlots;
        }
    }

    public interface Item
    {
        /// <summary>
        /// Coordinate on the X-Axis
        /// </summary>
        float getX();

        /// <summary>
        /// Coordinate on the Y-Axis
        /// </summary>
        float getY();
    }

    @Getter
    @EqualsAndHashCode
    public static class Key
    {
        private final float x;
        private final float y;

        public Key(float x, float y)
        {
            this.x = x;
            this.y = y;
        }
    }

    @Getter
    public static class Node<T extends Item>
    {
        @Getter
        private enum Index {
            UPPER_LEFT(0, 0),
            UPPER_RIGHT(1, 0),
            BOTTOM_LEFT(0, 1),
            BOTTOM_RIGHT(1, 1);

            private final int id;
            private final static Map<Integer, Index> map = new HashMap<>();
            static {
                map.put(UPPER_LEFT.id, UPPER_LEFT);
                map.put(UPPER_RIGHT.id, UPPER_RIGHT);
                map.put(BOTTOM_LEFT.id, BOTTOM_LEFT);
                map.put(BOTTOM_RIGHT.id, BOTTOM_RIGHT);
            }

            Index(final int col, final int row) {
                this.id = getIdFromColAndRow(col, row);
            }

            private static int getIdFromColAndRow(final int col, final int row) {
                return col + (row * 2);
            }

            public static Index get(final int col, final int row) {
                return map.get(getIdFromColAndRow(col, row));
            }
        }

        private final float centerX;
        private final float centerY;

        private final float width;
        private final float height;
        private final float widthHalf;
        private final float heightHalf;
        private final float minWidth;
        private final float minHeight;

        private final float left;
        private final float right;
        private final float up;
        private final float down;

        private final int capacity;
        private final FairMap<Key, T> items = FairMap.asHashMap();

        private Node<T> upperLeft;
        private Node<T> upperRight;
        private Node<T> bottomLeft;
        private Node<T> bottomRight;

        private boolean isLeaf;
        private int depth;

        /** --------------------------------------------------------------------------------- */

        private Node(
                final int capacity,
                final float centerX,
                final float centerY,
                final float minWidth,
                final float minHeight,
                final float maxWidth,
                final float maxHeight
        ) {
            this.capacity = capacity;

            // Position
            this.centerX = centerX;
            this.centerY = centerY;

            // Width and Height
            this.width = maxWidth;
            this.height = maxHeight;
            this.minWidth = minWidth;
            this.minHeight = minHeight;

            // Half width and height
            this.widthHalf = this.width / 2.0f;
            this.heightHalf = this.height / 2.0f;

            // Corners
            this.left = this.centerX - this.widthHalf;
            this.right = this.centerX + this.widthHalf;
            this.up = this.centerY - this.heightHalf;
            this.down = this.centerY + this.heightHalf;

            // Final state
            isLeaf = true;
        }

        private Node(Node<T> parent, final Index index)
        {
            this(
                    parent.capacity, // > (int)QuadTreeCapacity.Tiny ? Parent._capacity >> 1 : Parent._capacity,
                    index.getId() % 2 == 0 ? parent.centerX - (parent.widthHalf / 2f) : parent.centerX + (parent.widthHalf / 2f),
                    index.getId() < 2      ? parent.centerY - (parent.heightHalf / 2f) : parent.centerY + (parent.heightHalf / 2f),
                    parent.minWidth,
                    parent.minHeight,
                    parent.width / 2.0f,
                    parent.height / 2.0f
            );
            // Depth
            this.depth = parent.depth + 1;
        }

        /** --------------------------------------------------------------------------------- */

        /**
         * Tries to insert an item in this node.
         * If the node is FULL it will be converted from leaf to parent and subsequents nodes will be created.
         * Values from the current node will be transferred to the corresponding subsequent node.
         * Once the transfer is complete, the item will be inserted into the correct sub-node.
         * @param item to insert
         * @return true if operation was successful otherwise false.
         */
        public synchronized boolean insert(@NonNull final T item)
        {
            // Get final node where item will be Inserted
            return insert(this, item);
        }

        private synchronized static <T extends Item> boolean insert(
                @NonNull final Node<T> node,
                @NonNull final T item
        ) {
            // If node is null, we won't be able to insert
            if (!node.isInside(item.getX(), item.getY())) return false;

            if(node.isLeaf) {

                if(!node.isFull() || (
                        node.widthHalf <= node.minWidth || node.heightHalf <= node.minHeight
                )) {
                    return node.add(item);
                } else { // TODO: Set param like "Allow override"
                    // Create children
                    node.upperLeft = new Node<T>(node, Index.UPPER_LEFT);
                    node.upperRight = new Node<T>(node, Index.UPPER_RIGHT);
                    node.bottomLeft = new Node<T>(node, Index.BOTTOM_LEFT);
                    node.bottomRight = new Node<T>(node, Index.BOTTOM_RIGHT);

                    // Move every child
                    node.items.forEach(entry -> {
                        final Key key = entry.getKey();
                        final T data = entry.getValue();
                        final Index index = node.getIndexFromCoordinates(key.getX(), key.getY());
                        if(index != null) {
                            switch (index) {
                                case UPPER_LEFT:
                                    insert(node.upperLeft, data);
                                    break;
                                case UPPER_RIGHT:
                                    insert(node.upperRight, data);
                                    break;
                                case BOTTOM_LEFT:
                                    insert(node.bottomLeft, data);
                                    break;
                                case BOTTOM_RIGHT:
                                    insert(node.bottomRight, data);
                                    break;
                            }
                        }
                    });

                    // Remove every item in this node
                    node.items.clear();

                    // Switch to a node
                    node.isLeaf = false;

                    // Finally insert new item
                    return insert(node, item);
                }
            } else {
                final Index index = node.getIndexFromCoordinates(item.getX(), item.getY());
                if(index != null) {
                    switch (index) {
                        case UPPER_LEFT:
                            return insert(node.upperLeft, item);
                        case UPPER_RIGHT:
                            return insert(node.upperRight, item);
                        case BOTTOM_LEFT:
                            return insert(node.bottomLeft, item);
                        case BOTTOM_RIGHT:
                            return insert(node.bottomRight, item);
                    }
                }
            }
            return false;
        }

        /**
         * Removes an item from the node.
         * @param item
         * @return
         */
        public synchronized boolean remove(@NonNull final T item) {
            final QuadTree.Key key = getKeyFromItem(item);
            final QuadTree.Node<T> node = getNode(key);
            if(node.contains(item)) {
                node.items.remove(key);
                return true;
            } else return false;
        }

        public synchronized void remove(@NonNull final Predicate<T> predicate) {
            all(predicate).forEach(this::remove);
        }

        /**
         * Adds an item to the node.
         * No validation is made upon the capacity of the node.
         * @param item to add.
         * @return true if item has been added otherwise false.
         */
        private boolean add(@NonNull final T item)
        {
            // Generate a key for the new location
            final Key key = new Key(item.getX(), item.getY());

            // Try to insert item
            if (items.has(key)) return false;
            else {
                items.add(key, item);
                return true;
            }
        }

        /**
         * Check if this node contains the given item.
         * @param item item to look for.
         * @return true if the item was found otherwise false.
         */
        public boolean contains(@NonNull final T item)
        {
            boolean exists = false;

            if (this.isLeaf)
            {
                exists = items.get(i -> i.equals(item)) != null;
            } else {
                if(upperLeft != null) exists = upperLeft.contains(item);
                if(!exists && upperRight != null) exists = upperRight.contains(item);
                if(!exists && bottomLeft != null) exists = bottomLeft.contains(item);
                if(!exists && bottomRight != null) exists = bottomRight.contains(item);
            }

            return exists;
        }

        /**
         * Returns a {@link Key} for the given item.
         * @param item used to create the key.
         * @return a key for the given item.
         */
        public Key getKeyFromItem(@NonNull final T item)
        {
            return new Key(item.getX(), item.getY());
        }

        /**
         * Search for an item at the exact given coordinates.
         * @param x coordinates
         * @param y coordinates
         * @return an item at the exact given coordinates or null.
         */
        public T find(final float x, final float y)
        {
            if(isInside(x, y))
            {
                if (this.isLeaf) return items.get(new Key(x, y));
                else {
                    final Node<T> node = getNode(x, y);
                    if(node != null) return node.find(x, y);
                }
            }
            return null;
        }

        /**
         * Search for items around the given coordinates.
         * @param x coordinates
         * @param y coordinates
         * @param radius around x,y
         * @return a Collection of items that are inside the circle defined by x,y,radius.
         */
        public Collection<T> find(final float x, final float y, final float radius)
        {
            final Collection<T> result = new ArrayList<>();

            if (isInside(x, y))
            {
                if (this.isLeaf)
                {
                    for(final Key key: items.keys(key -> Math.sqrt(
                            ((x - key.getX()) * (x - key.getX())) +
                                    ((y - key.getY()) * (y - key.getY()))
                    ) <= radius)) {
                        result.add(items.get(key));
                    }
                } else {
                    if(upperLeft != null) result.addAll(upperLeft.find(x, y, radius));
                    if(upperRight != null) result.addAll(upperRight.find(x, y, radius));
                    if(bottomLeft != null) result.addAll(bottomLeft.find(x, y, radius));
                    if(bottomRight != null) result.addAll(bottomRight.find(x, y, radius));
                }
            }

            return result;
        }

        /**
         * Return all items of this node and its children. (Iterative).
         * @return a Collection of items contained in this node and all its children.
         */
        public Collection<T> all()
        {
            if (this.isLeaf) return items.values();
            else {
                List<T> items = new ArrayList<>();
                if(upperLeft != null) items.addAll(upperLeft.all());
                if(upperRight != null) items.addAll(upperRight.all());
                if(bottomLeft != null) items.addAll(bottomLeft.all());
                if(bottomRight != null) items.addAll(bottomRight.all());
                return items;
            }
        }

        /**
         * Returns a Collection of {@code <T>} of this node or its children that matches the predicate.
         * @param predicate Filter function applied to items.
         * @return a Collection of {@code <T>} of this node or its children that matches the predicate.
         */
        public @NonNull Collection<T> all(@NonNull final Predicate<T> predicate)
        {
            if (this.isLeaf) return items.values(predicate);
            else {
                final List<T> result = new ArrayList<>();
                if(upperLeft != null) result.addAll(upperLeft.all(predicate));
                if(upperRight != null) result.addAll(upperRight.all(predicate));
                if(bottomLeft != null) result.addAll(bottomLeft.all(predicate));
                if(bottomRight != null) result.addAll(bottomRight.all(predicate));
                return result;
            }
        }

        /**
         * Returns the first Item {@code <T>} of this node or its children that matches the predicate.
         * @param predicate Filter function applied to items.
         * @return the first Item {@code <T>} of this node or its children that matches the predicate.
         */
        public @Nullable T first(@NonNull final Predicate<T> predicate)
        {
            T item = null;
            if (this.isLeaf) item = items.get(predicate);
            else {
                if(upperLeft != null) item = upperLeft.first(predicate);
                if(item == null && upperRight != null) item = upperRight.first(predicate);
                if(item == null && bottomLeft != null) item = bottomLeft.first(predicate);
                if(item == null && bottomRight != null) item = bottomRight.first(predicate);
            }
            return item;
        }

        /**
         * Empties this node and removes all sub-nodes and their items. (Iterative)
         */
        public void clear()
        {
            if (this.isLeaf)
            {
                items.clear();

                // Becomes a node
                this.isLeaf = false;
            } else {
                if(upperLeft != null) {
                    upperLeft.clear();
                    upperLeft = null;
                }
                if(upperRight != null) {
                    upperRight.clear();
                    upperRight = null;
                }
                if(bottomLeft != null) {
                    bottomLeft.clear();
                    bottomLeft = null;
                }
                if(bottomRight != null) {
                    bottomRight.clear();
                    bottomRight = null;
                }

                // Becomes a leaf
                this.isLeaf = true;
            }
        }

        public Node<T> getNode(@NonNull final QuadTree.Key key) {
            return getNode(key.x, key.y);
        }

        /**
         * Get a specific node.
         * @param x coordinates
         * @param y coordinates
         * @return a specific node.
         */
        public Node<T> getNode(final float x, final float y)
        {
            if(isInside(x, y))
            {
                if(this.isLeaf) return this;
                else {
                    final Index index = getIndexFromCoordinates(x, y);
                    if(index != null) {
                        switch (index) {
                            case UPPER_LEFT:
                                return upperLeft != null ? upperLeft.getNode(x, y) : null;
                            case UPPER_RIGHT:
                                return upperRight != null ? upperRight.getNode(x, y) : null;
                            case BOTTOM_LEFT:
                                return bottomLeft != null ? bottomLeft.getNode(x, y) : null;
                            case BOTTOM_RIGHT:
                                return bottomRight != null ? bottomRight.getNode(x, y) : null;
                        }
                    }
                }
            }
            return null;
        }

        /**
         * Counts the number of items in this node.
         * @return the number of items in this node.
         */
        public int count()
        {
            if (this.isLeaf) return items.size();
            else {
                int count = 0;
                if(upperLeft != null) count += upperLeft.count();
                if(upperRight != null) count += upperRight.count();
                if(bottomLeft != null) count += bottomLeft.count();
                if(bottomRight != null) count += bottomRight.count();
                return count;
            }
        }

        /**
         * Tells if the coordinates (x,y) are inside this node.
         * @param x coordinates
         * @param y coordinates
         * @return true if the coordinates are inside this node bounding box otherwise false.
         */
        public boolean isInside(float x, float y)
        {
            return (x >= this.left && x < this.right) && (y >= this.up && y < this.down);
        }

        /**
         * Returns true if this node is full otherwise false.
         * @return true if this node is full otherwise false.
         */
        public boolean isFull()
        {
            return isLeaf && items.size() >= getCapacity();
        }

        /**
         * Returns true if this node is empty otherwise false.
         * @return true if this node is empty otherwise false.
         */
        public boolean isEmpty()
        {
            return isLeaf && items.isEmpty();
        }

        /**
         * Returns an index corresponding to the inner node of this node.
         * 0 : upper left
         * 1 : upper right
         * 2 : bottom left
         * 3 : bottom right
         * @param x coordinates
         * @param y coordinates
         * @return
         */
        private Index getIndexFromCoordinates(float x, float y)
        {
            if (this.isLeaf) return null;
            int col = x < this.centerX ? 0 : 1;
            int row = y < this.centerY ? 0 : 1;
            return Index.get(col, row);
        }

        @Override
        public String toString() {
            if(isLeaf) return "Node{" +
                    "centerX=" + centerX +
                    ", centerY=" + centerY +
                    ", width=" + width +
                    ", height=" + height +
                    ", capacity=" + capacity +
                    ", items=" + items.size() +
                    ", isLeaf=" + isLeaf +
                    ", depth=" + depth +
                    '}';
            else return upperLeft.toString() + upperRight.toString() + bottomLeft.toString() + bottomRight.toString();
        }
    }
}

```
